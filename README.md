skyline-vr-game
<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>SKY RAIDERS — WebXR Flight Tycoon</title>
<style>
*{box-sizing:border-box}
body{margin:0;overflow:hidden;background:#07111b;color:#eafaff;font:14px system-ui,sans-serif}
canvas{display:block}
.panel{
  position:fixed;z-index:3;background:#071522d9;border:1px solid #67eaff88;
  border-radius:10px;box-shadow:0 0 22px #20dfff24;backdrop-filter:blur(8px)
}
#hud{top:14px;left:14px;padding:12px 16px;line-height:1.7;min-width:220px}
#shop{top:14px;right:14px;padding:9px;display:grid;gap:7px;width:205px}
button{
  color:#eafaff;background:#123147e8;border:1px solid #55dfff88;
  border-radius:8px;padding:9px;cursor:pointer
}
button:hover{background:#1a5570}
#help{bottom:12px;left:14px;padding:9px 12px;color:#d4e7ef}
#reticle{
  position:fixed;z-index:2;left:50%;top:50%;width:20px;height:20px;
  transform:translate(-50%,-50%);border:1px solid #9af8ff;
  border-radius:50%;box-shadow:0 0 14px #29e7ff;pointer-events:none
}
#reticle:before,#reticle:after{content:"";position:absolute;background:#9af8ff}
#reticle:before{width:34px;height:1px;left:-8px;top:9px}
#reticle:after{height:34px;width:1px;left:9px;top:-8px}
#toast{position:fixed;z-index:3;top:28%;width:100%;text-align:center;
  color:#bafaff;font-size:28px;font-weight:800;text-shadow:0 0 18px #13dfff;
  opacity:0;transition:opacity .25s;pointer-events:none}
@media(max-width:650px){#shop{top:auto;bottom:65px;width:165px}#help{max-width:55vw}}
</style>
</head>
<body>
<div id="hud" class="panel">
  <b>SKY RAIDERS <span style="color:#58e9ff">/ TYCOON</span></b><br>
  크레딧 <span id="money">0</span> · 점수 <span id="score">0</span><br>
  속도 <span id="speed">0</span> · 통과한 링 <span id="rings">0</span>
</div>
<div id="shop" class="panel">
  <button id="engine">엔진 업그레이드 · 100</button>
  <button id="cannon">연사 업그레이드 · 100</button>
  <button id="repair">기체 수리 · 50</button>
</div>
<div id="reticle"></div>
<div id="toast"></div>
<div id="help" class="panel">
  W/S 속도 · 방향키 조종 · A/D 기울기 · Space 발사<br>
  VR: 고개로 조준 · 컨트롤러 트리거 발사
</div>

<script type="module">
import * as THREE from 'https://cdn.jsdelivr.net/npm/three@0.180.0/build/three.module.js';
import { VRButton } from 'https://cdn.jsdelivr.net/npm/three@0.180.0/examples/jsm/webxr/VRButton.js';

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x75b9dc);
scene.fog = new THREE.Fog(0x8fc4dd, 140, 850);

const camera = new THREE.PerspectiveCamera(74, innerWidth/innerHeight, .1, 1600);
const renderer = new THREE.WebGLRenderer({antialias:true, powerPreference:"high-performance"});
renderer.setSize(innerWidth,innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio,1.7));
renderer.xr.enabled = true;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.14;
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
document.body.appendChild(renderer.domElement);
document.body.appendChild(VRButton.createButton(renderer));

scene.add(new THREE.HemisphereLight(0xccefff,0x425044,2.0));
const sun = new THREE.DirectionalLight(0xffedcf,3.5);
sun.position.set(-100,180,-80);
sun.castShadow=true;
sun.shadow.mapSize.set(1024,1024);
scene.add(sun);

const sea = new THREE.Mesh(
  new THREE.PlaneGeometry(4000,4000),
  new THREE.MeshStandardMaterial({color:0x247f9b,roughness:.36,metalness:.22})
);
sea.rotation.x=-Math.PI/2; sea.position.y=-28; sea.receiveShadow=true; scene.add(sea);

const land = new THREE.Group();
const mountainMat = new THREE.MeshStandardMaterial({color:0x63786c,roughness:1});
const snowMat = new THREE.MeshStandardMaterial({color:0xd6e4dc,roughness:1});
for(let i=0;i<145;i++){
  const h=25+Math.random()*105;
  const m=new THREE.Mesh(new THREE.ConeGeometry(15+Math.random()*32,h,5),mountainMat);
  m.position.set((Math.random()-.5)*1100,-28+h/2,-100-Math.random()*1000);
  m.rotation.y=Math.random()*6;
  m.castShadow=true; land.add(m);
  if(h>90){
    const cap=new THREE.Mesh(new THREE.ConeGeometry(8,h*.22,5),snowMat);
    cap.position.copy(m.position);cap.position.y+=h*.31;land.add(cap);
  }
}
scene.add(land);

// 구름 덩어리
const clouds=[];
const cloudMat=new THREE.MeshStandardMaterial({color:0xf4fbff,roughness:1});
for(let i=0;i<48;i++){
  const g=new THREE.Group();
  const x=(Math.random()-.5)*600, y=20+Math.random()*80, z=-60-Math.random()*900;
  for(let j=0;j<5;j++){
    const puff=new THREE.Mesh(new THREE.SphereGeometry(5+Math.random()*5,10,8),cloudMat);
    puff.position.set((j-2)*6,Math.random()*3,Math.random()*5);g.add(puff);
  }
  g.position.set(x,y,z);scene.add(g);clouds.push(g);
}

// 항공기
const craft=new THREE.Group();
scene.add(craft);
craft.position.set(0,12,0);
camera.position.set(0,.72,1.25);
craft.add(camera);

const bodyMat=new THREE.MeshStandardMaterial({color:0x9bb5c1,metalness:.78,roughness:.24});
const darkMat=new THREE.MeshStandardMaterial({color:0x203748,metalness:.7,roughness:.28});
const glassMat=new THREE.MeshStandardMaterial({
  color:0x36c9ed,metalness:.5,roughness:.13,transparent:true,opacity:.68
});
function addMesh(parent,geo,mat,pos,scale){
  const m=new THREE.Mesh(geo,mat);m.position.set(...pos);
  if(scale)m.scale.set(...scale);m.castShadow=true;m.receiveShadow=true;parent.add(m);return m;
}
// 기체 동체와 코
addMesh(craft,new THREE.CylinderGeometry(.32,.65,5.8,12),bodyMat,[0,0,-2.4],[1,1,1]).rotation.x=Math.PI/2;
addMesh(craft,new THREE.ConeGeometry(.33,1.8,12),bodyMat,[0,0,-6.1],[1,1,1]).rotation.x=-Math.PI/2;
// 주날개
addMesh(craft,new THREE.BoxGeometry(10,.16,1.65),darkMat,[0,-.08,-2.7]);
// 꼬리날개와 수직꼬리
addMesh(craft,new THREE.BoxGeometry(4,.13,.8),bodyMat,[0,.18,.1]);
addMesh(craft,new THREE.BoxGeometry(.16,1.5,.9),bodyMat,[0,.72,.15]);
// 조종석 유리
addMesh(craft,new THREE.SphereGeometry(.72,18,12),glassMat,[0,.48,-3.5],[.76,.53,1.8]);
// 엔진 노즐
for(const side of [-1,1]){
  addMesh(craft,new THREE.CylinderGeometry(.25,.34,1.1,12),darkMat,[side*.55,-.12,.9],[1,1,1]).rotation.x=Math.PI/2;
  const flame=addMesh(craft,new THREE.ConeGeometry(.22,1.1,10),
    new THREE.MeshBasicMaterial({color:0x35cfff}),[side*.55,-.12,1.65]);
  flame.rotation.x=Math.PI/2;flame.userData.flame=true;
}

// 조종석 프레임
const cockpit=new THREE.Group();
const frameMat=new THREE.MeshStandardMaterial({color:0x142b3c,metalness:.75,roughness:.25});
function beam(a,b,r=.055){
  const start=new THREE.Vector3(...a),end=new THREE.Vector3(...b),d=end.clone().sub(start);
  const mesh=new THREE.Mesh(new THREE.CylinderGeometry(r,r,d.length(),9),frameMat);
  mesh.position.copy(start).add(end).multiplyScalar(.5);
  mesh.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),d.normalize());
  cockpit.add(mesh);
}
beam([-1,-.75,-1.2],[-.46,.13,-3]);
beam([1,-.75,-1.2],[.46,.13,-3]);
beam([-.46,.13,-3],[.46,.13,-3]);
beam([-1,-.75,-1.2],[1,-.75,-1.2]);
const dash=new THREE.Mesh(new THREE.BoxGeometry(2,.15,.48),frameMat);
dash.position.set(0,-.68,-1.4);cockpit.add(dash);camera.add(cockpit);

// 코스 링과 장애물
const rings=[], obstacles=[];
const ringMat=new THREE.MeshStandardMaterial({
  color:0x50f5ff,emissive:0x00aabb,emissiveIntensity:2.5,
  metalness:.35,roughness:.2
});
for(let i=0;i<32;i++){
  const z=-100-i*58,x=(Math.random()-.5)*36,y=7+Math.random()*20;
  const ring=new THREE.Mesh(new THREE.TorusGeometry(8,.42,14,56),ringMat);
  ring.position.set(x,y,z);ring.castShadow=true;scene.add(ring);
  rings.push({mesh:ring,done:false});
  for(const side of [-1,1]){
    const rock=new THREE.Mesh(
      new THREE.DodecahedronGeometry(2+Math.random()*3,1),
      new THREE.MeshStandardMaterial({color:0x52616b,roughness:.85})
    );
    rock.position.set(x+side*(13+Math.random()*4),y+(Math.random()-.5)*8,z-18);
    rock.rotation.set(Math.random(),Math.random(),Math.random());
    rock.castShadow=true;scene.add(rock);obstacles.push(rock);
  }
}

// 가상 표적
const targets=[],shots=[],particles=[];
const targetMat=new THREE.MeshStandardMaterial({
  color:0xff735d,emissive:0x74180c,emissiveIntensity:1.5,metalness:.5,roughness:.3
});
function spawnTarget(){
  const t=new THREE.Mesh(new THREE.IcosahedronGeometry(1.55,1),targetMat);
  t.position.set((Math.random()-.5)*38,6+Math.random()*24,-100-Math.random()*180);
  t.userData.phase=Math.random()*6.28;scene.add(t);targets.push(t);
}

// 웹 오디오로 만든 엔진음·발사음·보상음
let audio=null,engineOsc=null,engineGain=null,lastShot=0;
function audioStart(){
  if(audio)return;
  audio=new (window.AudioContext||window.webkitAudioContext)();
  engineOsc=audio.createOscillator();engineOsc.type="sawtooth";
  engineGain=audio.createGain();engineGain.gain.value=.018;
  const filter=audio.createBiquadFilter();filter.type="lowpass";filter.frequency.value=260;
  engineOsc.connect(filter).connect(engineGain).connect(audio.destination);
  engineOsc.start();
}
function tone(freq,duration,type="sine",volume=.07){
  if(!audio)return;
  const o=audio.createOscillator(),g=audio.createGain();
  o.type=type;o.frequency.setValueAtTime(freq,audio.currentTime);
  o.frequency.exponentialRampToValueAtTime(Math.max(40,freq*.48),audio.currentTime+duration);
  g.gain.setValueAtTime(volume,audio.currentTime);
  g.gain.exponentialRampToValueAtTime(.001,audio.currentTime+duration);
  o.connect(g).connect(audio.destination);o.start();o.stop(audio.currentTime+duration);
}
function fire(){
  audioStart();
  if(performance.now()-lastShot<fireDelay)return;
  lastShot=performance.now();
  const dir=new THREE.Vector3();camera.getWorldDirection(dir);
  const s=new THREE.Mesh(new THREE.SphereGeometry(.13,8,8),
    new THREE.MeshBasicMaterial({color:0x8cffff}));
  s.position.copy(camera.getWorldPosition(new THREE.Vector3())).addScaledVector(dir,1.8);
  s.userData.vel=dir.multiplyScalar(230);scene.add(s);shots.push(s);
  tone(680,.11,"square",.035);
}
const keys={};
addEventListener("keydown",e=>{
  keys[e.key.toLowerCase()]=true;
  if(e.code==="Space"){e.preventDefault();fire();}
  audioStart();
});
addEventListener("keyup",e=>keys[e.key.toLowerCase()]=false);
renderer.domElement.addEventListener("pointerdown",()=>{audioStart();fire();});
for(const c of [renderer.xr.getController(0),renderer.xr.getController(1)]){
  c.addEventListener("select",fire);scene.add(c);
}

let speed=50,money=0,score=0,claimed=0,fireDelay=250,engineLevel=0;
const engineButton=document.querySelector("#engine");
const gunButton=document.querySelector("#cannon");
const repairButton=document.querySelector("#repair");
function hud(){
  document.querySelector("#money").textContent=money;
  document.querySelector("#score").textContent=score;
  document.querySelector("#speed").textContent=Math.round(speed);
  document.querySelector("#rings").textContent=claimed;
}
function toast(text){
  const el=document.querySelector("#toast");el.textContent=text;el.style.opacity=1;
  clearTimeout(toast.timer);toast.timer=setTimeout(()=>el.style.opacity=0,1000);
}
engineButton.onclick=()=>{
  if(money>=100){money-=100;engineLevel++;toast("엔진 출력 업그레이드!");hud();}
  else toast("크레딧이 부족합니다");
};
gunButton.onclick=()=>{
  if(money>=100){money-=100;fireDelay=Math.max(90,fireDelay-35);toast("연사 속도 업그레이드!");hud();}
  else toast("크레딧이 부족합니다");
};
repairButton.onclick=()=>{
  if(money>=50){money-=50;toast("기체 점검 완료");hud();}
  else toast("크레딧이 부족합니다");
};

function burst(pos){
  for(let i=0;i<18;i++){
    const p=new THREE.Mesh(new THREE.SphereGeometry(.12+Math.random()*.14,6,6),
      new THREE.MeshBasicMaterial({color:i%2?0xffbd58:0x5beaff}));
    p.position.copy(pos);
    p.userData.vel=new THREE.Vector3((Math.random()-.5)*20,Math.random()*15,(Math.random()-.5)*20);
    p.userData.life=.55+Math.random()*.45;scene.add(p);particles.push(p);
  }
  tone(190,.32,"sawtooth",.08);
}

let spawnClock=0;
const clock=new THREE.Clock(),forward=new THREE.Vector3();
function animate(){
  const dt=Math.min(clock.getDelta(),.04);
  if(keys.w||keys.arrowup)speed=Math.min(135,speed+(30+engineLevel*8)*dt);
  if(keys.s||keys.arrowdown)speed=Math.max(22,speed-34*dt);

  const turn=1.05*dt;
  if(keys.arrowleft)craft.rotation.y+=turn;
  if(keys.arrowright)craft.rotation.y-=turn;
  if(keys.a)craft.rotation.z+=turn;
  if(keys.d)craft.rotation.z-=turn;
  if(keys.arrowup)craft.rotation.x-=turn*.58;
  if(keys.arrowdown)craft.rotation.x+=turn*.58;

  craft.getWorldDirection(forward);
  craft.position.addScaledVector(forward,speed*dt);
  craft.rotation.z*=.995;

  if(engineOsc){
    engineOsc.frequency.setTargetAtTime(65+speed*1.9,audio.currentTime,.08);
    engineGain.gain.setTargetAtTime(.012+speed/7000,audio.currentTime,.08);
  }
  craft.children.forEach(m=>{if(m.userData.flame)m.scale.setScalar(.75+Math.random()*.6);});
  clouds.forEach(c=>{c.position.z+=speed*dt*.12;if(c.position.z>80)c.position.z=-900;});

  for(const r of rings){
    if(!r.done&&craft.position.z<r.mesh.position.z){
      r.done=true;
      const dx=craft.position.x-r.mesh.position.x;
      const dy=craft.position.y-r.mesh.position.y;
      if(Math.hypot(dx,dy)<7.3){
        r.mesh.material=new THREE.MeshStandardMaterial({
          color:0x7bffad,emissive:0x16b657,emissiveIntensity:2
        });
        claimed++;score+=100;money+=25;toast("+100 · 링 통과 보상");tone(900,.22,"sine",.08);
      }else r.mesh.material.color.set(0x536471);
    }
    r.mesh.rotation.z+=dt*.4;
  }

  // 장애물에 가까우면 감속, 간단한 충돌 효과
  for(const o of obstacles){
    if(o.position.distanceTo(craft.position)<5){
      speed=Math.max(22,speed-22);o.position.x+=24;toast("장애물 접촉 · 감속");
    }
  }

  spawnClock+=dt;
  if(spawnClock>1.45){spawnClock=0;spawnTarget();}
  for(let i=targets.length-1;i>=0;i--){
    const t=targets[i];t.position.z+=17*dt;t.position.y+=Math.sin(performance.now()*.002+t.userData.phase)*dt*2;
    t.rotation.x+=dt;t.rotation.y+=dt*1.4;
    if(t.position.z>craft.position.z+15){scene.remove(t);targets.splice(i,1);}
  }

  for(let i=shots.length-1;i>=0;i--){
    const s=shots[i];s.position.addScaledVector(s.userData.vel,dt);
    let hit=false;
    for(let j=targets.length-1;j>=0;j--){
      if(s.position.distanceTo(targets[j].position)<2.1){
        burst(targets[j].position);
        scene.remove(targets[j]);targets.splice(j,1);
        score+=50;money+=10;hit=true;break;
      }
    }
    if(hit||s.position.distanceTo(craft.position)>300){scene.remove(s);shots.splice(i,1);}
  }

  for(let i=particles.length-1;i>=0;i--){
    const p=particles[i];p.userData.life-=dt;
    p.position.addScaledVector(p.userData.vel,dt);p.userData.vel.multiplyScalar(.96);
    p.material.opacity=Math.max(0,p.userData.life);p.material.transparent=true;
    if(p.userData.life<=0){scene.remove(p);particles.splice(i,1);}
  }

  hud();
  renderer.render(scene,camera);
}
renderer.setAnimationLoop(animate);
addEventListener("resize",()=>{
  camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
});
</script>
</body>
</html>
