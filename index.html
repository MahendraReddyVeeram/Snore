<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Snore Alert</title>
<style>
body{margin:0;background:#0f1424;color:#e8ebf5;font:17px/1.5 system-ui,sans-serif}
main{max-width:420px;margin:auto;padding:20px;text-align:center}
button{width:100%;padding:16px;margin:8px 0;border:0;border-radius:12px;font-size:18px;background:#5b7cfa;color:#fff}
button.alt{background:#2a3350}
input[type=range]{width:100%}
meter{width:100%;height:24px}
.count{font-size:56px;margin:8px 0}
small{color:#9aa4c2}
</style>
</head>
<body>
<main>
  <h1>Snore Alert</h1>
  <p id="status">Press Start before you sleep.</p>
  <meter id="level" min="0" max="0.3" value="0"></meter>
  <div class="count" id="count">0</div>
  <div>alerts tonight</div>
  <button id="start">Start</button>
  <button id="test" class="alt">Test alert sound</button>
  <p><label>Sensitivity (right = more)<input id="sens" type="range" min="1" max="10" value="5"></label></p>
  <p><label>Alert volume<input id="vol" type="range" min="1" max="10" value="4"></label></p>
  <p><small>Keep the screen on, the charger connected and this page open. It listens for repeated low noises, so it can miss snores or react to other sounds. Audio is not recorded or sent anywhere. This is not a medical device.</small></p>
</main>
<script>
// A snore here = a low-pitched noise lasting 0.3-3 s. Three in a row, 1.5-8 s apart, raise an alert.
function makeDetector(){
  let begin=null, starts=[];
  return function(t, loud){
    if(loud){ if(begin===null) begin=t; return false; }
    if(begin===null) return false;
    const length=t-begin, at=begin; begin=null;
    if(length<0.3 || length>3) return false;
    const gap=starts.length ? at-starts[starts.length-1] : null;
    if(gap!==null && (gap<1.5 || gap>8)) starts=[];
    starts.push(at);
    if(starts.length<3) return false;
    starts=[]; return true;
  };
}
const $=id=>document.getElementById(id);
let ctx, stream, timer, lock, muteUntil=0, count=0;

function audio(){ ctx=ctx||new (window.AudioContext||window.webkitAudioContext)(); ctx.resume(); return ctx; }
function beep(){
  const c=audio(), v=$('vol').value/10;
  [0,0.35,0.7].forEach(d=>{
    const o=c.createOscillator(), g=c.createGain(), t=c.currentTime+d;
    o.frequency.value=880;
    g.gain.setValueAtTime(0.001,t);
    g.gain.exponentialRampToValueAtTime(v,t+0.05);
    g.gain.exponentialRampToValueAtTime(0.001,t+0.25);
    o.connect(g).connect(c.destination); o.start(t); o.stop(t+0.3);
  });
  if(navigator.vibrate) navigator.vibrate([300,200,300]);
}
async function keepAwake(){ try{ lock=await navigator.wakeLock.request('screen'); }catch(e){} }

async function start(){
  try{
    stream=await navigator.mediaDevices.getUserMedia({audio:{echoCancellation:false,noiseSuppression:false,autoGainControl:false}});
  }catch(e){ $('status').textContent='Microphone not available. Open this page with https and allow the microphone.'; return; }
  const c=audio(), an=c.createAnalyser();
  an.fftSize=2048;
  c.createMediaStreamSource(stream).connect(an);
  const wave=new Float32Array(an.fftSize), freq=new Uint8Array(an.frequencyBinCount);
  const hz=c.sampleRate/an.fftSize, detect=makeDetector();
  timer=setInterval(()=>{
    an.getFloatTimeDomainData(wave); an.getByteFrequencyData(freq);
    const rms=Math.sqrt(wave.reduce((s,x)=>s+x*x,0)/wave.length);
    $('level').value=rms;
    let low=0, all=0;
    freq.forEach((x,i)=>{ all+=x*x; if(i*hz>=60 && i*hz<=1000) low+=x*x; });
    const now=performance.now()/1000;
    if(now<muteUntil) return;
    const threshold=0.11-$('sens').value*0.01;
    if(detect(now, rms>threshold && low>all*0.5)){
      muteUntil=now+20; count++; $('count').textContent=count; beep();
    }
  },100);
  keepAwake();
  $('start').textContent='Stop'; $('status').textContent='Listening...';
}
function stop(){
  clearInterval(timer); timer=null;
  stream.getTracks().forEach(t=>t.stop());
  if(lock) lock.release();
  $('level').value=0; $('start').textContent='Start'; $('status').textContent='Stopped.';
}
let busy=false;
$('start').onclick=async()=>{ if(busy) return; busy=true; if(timer) stop(); else await start(); busy=false; };
$('test').onclick=()=>{ muteUntil=performance.now()/1000+3; beep(); };
document.addEventListener('visibilitychange',()=>{ if(timer && document.visibilityState==='visible'){ audio(); keepAwake(); } });
</script>
</body>
</html>
