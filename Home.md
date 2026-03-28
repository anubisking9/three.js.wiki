Welcome to the three.js wiki<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width,initial-scale=1.0" />
<title>Binary Field Mothership</title>
<style>
  html,body{margin:0;height:100%;overflow:hidden;background:#000}
  canvas{display:block}
  #hud{
    position:fixed;left:12px;top:12px;z-index:10;
    color:#9cff9c;font:12px monospace;
    background:rgba(0,0,0,.35);
    border:1px solid rgba(120,255,120,.2);
    padding:10px 12px;line-height:1.5
  }
</style>
</head>
<body>
<div id="hud">
CLICK TO LOCK<br>
WASD = move<br>
MOUSE = look<br>
SHIFT = descend<br>
SPACE = rise<br>
Q = boost
</div>

<script type="module">
import * as THREE from 'https://unpkg.com/three@0.160.0/build/three.module.js';

const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2(0x001100, 0.018);

const camera = new THREE.PerspectiveCamera(72, innerWidth / innerHeight, 0.1, 4000);
camera.position.set(0, 8, 40);

const renderer = new THREE.WebGLRenderer({ antialias:true });
renderer.setSize(innerWidth, innerHeight);
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.outputColorSpace = THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

// lights
scene.add(new THREE.AmbientLight(0x66ff99, 0.25));

const hemi = new THREE.HemisphereLight(0x66ff99, 0x001100, 0.7);
scene.add(hemi);

const shipGlow = new THREE.PointLight(0x88ff88, 2.5, 300);
shipGlow.position.set(0, 55, -220);
scene.add(shipGlow);

// floor
const floor = new THREE.Mesh(
  new THREE.PlaneGeometry(1200, 3000, 1, 1),
  new THREE.MeshStandardMaterial({
    color: 0x031403,
    metalness: 0.1,
    roughness: 0.9
  })
);
floor.rotation.x = -Math.PI / 2;
floor.position.y = 0;
floor.position.z = -1100;
scene.add(floor);

// binary field particles
const cols = 220;
const rows = 520;
const total = cols * rows;
const positions = new Float32Array(total * 3);
const speeds = new Float32Array(total);
let ptr = 0;

for (let z = 0; z < rows; z++) {
  for (let x = 0; x < cols; x++) {
    const xx = (x - cols / 2) * 4.4;
    const zz = -z * 5.6;
    positions[ptr * 3 + 0] = xx + (Math.random() - 0.5) * 1.2;
    positions[ptr * 3 + 1] = 0.2 + Math.random() * 0.15;
    positions[ptr * 3 + 2] = zz;
    speeds[ptr] = 0.2 + Math.random() * 0.8;
    ptr++;
  }
}

const fieldGeo = new THREE.BufferGeometry();
fieldGeo.setAttribute('position', new THREE.BufferAttribute(positions, 3));

const fieldMat = new THREE.PointsMaterial({
  color: 0x66ff66,
  size: 0.55,
  transparent: true,
  opacity: 0.8
});

const field = new THREE.Points(fieldGeo, fieldMat);
scene.add(field);

// binary sprites as floating text planes
const glyphGroup = new THREE.Group();
scene.add(glyphGroup);

function makeTextSprite(char='0') {
  const c = document.createElement('canvas');
  c.width = 64; c.height = 64;
  const ctx = c.getContext('2d');
  ctx.clearRect(0,0,64,64);
  ctx.fillStyle = '#7fff7f';
  ctx.font = 'bold 44px monospace';
  ctx.textAlign = 'center';
  ctx.textBaseline = 'middle';
  ctx.fillText(char, 32, 34);
  const tex = new THREE.CanvasTexture(c);
  const mat = new THREE.SpriteMaterial({ map: tex, transparent:true, opacity:0.9 });
  return new THREE.Sprite(mat);
}

const glyphs = [];
for (let i = 0; i < 900; i++) {
  const s = makeTextSprite(Math.random() > 0.5 ? '1' : '0');
  s.position.set(
    (Math.random() - 0.5) * 900,
    0.4 + Math.random() * 1.2,
    -Math.random() * 2600
  );
  const scale = 1.4 + Math.random() * 1.8;
  s.scale.set(scale, scale, 1);
  glyphGroup.add(s);
  glyphs.push(s);
}

// mothership
const mothership = new THREE.Group();
scene.add(mothership);
mothership.position.set(0, 55, -220);

const body = new THREE.Mesh(
  new THREE.SphereGeometry(28, 48, 24),
  new THREE.MeshStandardMaterial({
    color: 0x0a140a,
    emissive: 0x113311,
    emissiveIntensity: 0.8,
    metalness: 0.85,
    roughness: 0.25
  })
);
body.scale.set(1.8, 0.35, 1.0);
mothership.add(body);

const dome = new THREE.Mesh(
  new THREE.SphereGeometry(10, 32, 16),
  new THREE.MeshStandardMaterial({
    color: 0x88ffaa,
    emissive: 0x66ff99,
    emissiveIntensity: 0.65,
    transparent: true,
    opacity: 0.22
  })
);
dome.position.y = 4;
dome.scale.y = 0.5;
mothership.add(dome);

for (let i = 0; i < 18; i++) {
  const a = (i / 18) * Math.PI * 2;
  const p = new THREE.Mesh(
    new THREE.SphereGeometry(1.1, 12, 12),
    new THREE.MeshBasicMaterial({ color: 0x99ff99 })
  );
  p.position.set(Math.cos(a) * 42, -3, Math.sin(a) * 18);
  mothership.add(p);
}

const beam = new THREE.Mesh(
  new THREE.CylinderGeometry(1.2, 22, 120, 32, 1, true),
  new THREE.MeshBasicMaterial({
    color: 0x66ff99,
    transparent: true,
    opacity: 0.18,
    side: THREE.DoubleSide
  })
);
beam.position.y = -58;
mothership.add(beam);

// walking figure
const walker = new THREE.Group();
scene.add(walker);
walker.position.set(0, 0, -170);

const torso = new THREE.Mesh(
  new THREE.CapsuleGeometry(1.2, 4, 4, 12),
  new THREE.MeshStandardMaterial({
    color: 0x0c1f0c,
    emissive: 0x44ff66,
    emissiveIntensity: 0.18
  })
);
torso.position.y = 5.8;
walker.add(torso);

const head = new THREE.Mesh(
  new THREE.SphereGeometry(1.05, 16, 16),
  new THREE.MeshStandardMaterial({
    color: 0x113311,
    emissive: 0x66ff88,
    emissiveIntensity: 0.15
  })
);
head.position.y = 9.2;
walker.add(head);

function limb(x, y, rot = 0) {
  const m = new THREE.Mesh(
    new THREE.BoxGeometry(0.55, 3.6, 0.55),
    new THREE.MeshStandardMaterial({ color: 0x153015, emissive: 0x33aa55, emissiveIntensity: 0.1 })
  );
  m.position.set(x, y, 0);
  m.rotation.z = rot;
  walker.add(m);
  return m;
}
const armL = limb(-1.8, 5.9, 0.15);
const armR = limb( 1.8, 5.9,-0.15);
const legL = limb(-0.65, 2.0, 0.05);
const legR = limb( 0.65, 2.0,-0.05);

// star haze
const starGeo = new THREE.BufferGeometry();
const starCount = 2400;
const starPos = new Float32Array(starCount * 3);
for (let i = 0; i < starCount; i++) {
  starPos[i * 3] = (Math.random() - 0.5) * 2000;
  starPos[i * 3 + 1] = Math.random() * 500 + 30;
  starPos[i * 3 + 2] = -Math.random() * 3000;
}
starGeo.setAttribute('position', new THREE.BufferAttribute(starPos, 3));
const stars = new THREE.Points(
  starGeo,
  new THREE.PointsMaterial({ color: 0x88ffbb, size: 0.7, transparent:true, opacity:0.7 })
);
scene.add(stars);

// controls
let locked = false;
let yaw = 0, pitch = -0.08;
const move = {f:0,b:0,l:0,r:0,u:0,d:0,boost:0};

renderer.domElement.addEventListener('click', () => {
  renderer.domElement.requestPointerLock();
});

document.addEventListener('pointerlockchange', () => {
  locked = document.pointerLockElement === renderer.domElement;
});

document.addEventListener('mousemove', e => {
  if (!locked) return;
  yaw -= e.movementX * 0.0022;
  pitch -= e.movementY * 0.0018;
  pitch = Math.max(-1.35, Math.min(1.35, pitch));
});

document.addEventListener('keydown', e => {
  if (e.code === 'KeyW') move.f = 1;
  if (e.code === 'KeyS') move.b = 1;
  if (e.code === 'KeyA') move.l = 1;
  if (e.code === 'KeyD') move.r = 1;
  if (e.code === 'Space') move.u = 1;
  if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') move.d = 1;
  if (e.code === 'KeyQ') move.boost = 1;
});
document.addEventListener('keyup', e => {
  if (e.code === 'KeyW') move.f = 0;
  if (e.code === 'KeyS') move.b = 0;
  if (e.code === 'KeyA') move.l = 0;
  if (e.code === 'KeyD') move.r = 0;
  if (e.code === 'Space') move.u = 0;
  if (e.code === 'ShiftLeft' || e.code === 'ShiftRight') move.d = 0;
  if (e.code === 'KeyQ') move.boost = 0;
});

const clock = new THREE.Clock();
const forward = new THREE.Vector3();
const right = new THREE.Vector3();
const up = new THREE.Vector3(0,1,0);
const q = new THREE.Quaternion();

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.033);
  const t = clock.elapsedTime;

  q.setFromEuler(new THREE.Euler(pitch, yaw, 0, 'YXZ'));
  camera.quaternion.copy(q);

  const fly = (move.boost ? 45 : 18) * dt;
  camera.getWorldDirection(forward);
  right.crossVectors(forward, up).normalize();

  if (move.f) camera.position.addScaledVector(forward, fly);
  if (move.b) camera.position.addScaledVector(forward, -fly);
  if (move.l) camera.position.addScaledVector(right, -fly);
  if (move.r) camera.position.addScaledVector(right, fly);
  if (move.u) camera.position.y += fly;
  if (move.d) camera.position.y -= fly;

  // field drift
  const arr = fieldGeo.attributes.position.array;
  for (let i = 0; i < total; i++) {
    arr[i * 3 + 1] = 0.15 + Math.sin(t * 2 + i * 0.02) * 0.04;
  }
  fieldGeo.attributes.position.needsUpdate = true;

  // glyph shimmer
  for (let i = 0; i < glyphs.length; i++) {
    const g = glyphs[i];
    g.material.opacity = 0.45 + Math.sin(t * 3 + i) * 0.35;
    g.position.y = 0.7 + Math.sin(t * 2 + i * 0.3) * 0.15;
  }

  // mothership pulse
  mothership.position.y = 55 + Math.sin(t * 1.4) * 2.2;
  mothership.rotation.y = t * 0.12;
  beam.material.opacity = 0.12 + Math.sin(t * 3.2) * 0.06;

  // walking animation
  walker.position.z += 2.4 * dt;
  if (walker.position.z > 10) walker.position.z = -170;
  armL.rotation.x = Math.sin(t * 5) * 0.8;
  armR.rotation.x = -Math.sin(t * 5) * 0.8;
  legL.rotation.x = -Math.sin(t * 5) * 0.8;
  legR.rotation.x = Math.sin(t * 5) * 0.8;
  walker.position.y = Math.abs(Math.sin(t * 10)) * 0.18;

  // keep camera above ground
  if (camera.position.y < 2) camera.position.y = 2;

  renderer.render(scene, camera);
}
animate();

addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
});
</script>
</body>
</html>