<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
    <meta name="theme-color" content="#1e1b4b">
    <title>Voice Reminder | تذكير صوتي</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Cairo', 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea, #764ba2);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 8px;
        }

        .app-container {
            width: 100%;
            max-width: 380px;
            max-height: 700px;
            background: white;
            border-radius: 32px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .screen {
            height: 100%;
            overflow-y: auto;
            background: #fef9e7;
            display: flex;
            flex-direction: column;
        }

        .status-bar {
            background: linear-gradient(135deg, #667eea, #764ba2);
            padding: 8px 16px;
            display: flex;
            justify-content: space-between;
            font-size: 11px;
            color: white;
        }

        .app-bar {
            background: white;
            padding: 8px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #e5e7eb;
        }

        .app-title {
            font-size: 16px;
            font-weight: bold;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .lang-btn {
            padding: 4px 8px;
            border-radius: 20px;
            cursor: pointer;
            font-size: 10px;
            background: #f3f4f6;
            display: inline-block;
            margin: 0 2px;
        }
        .lang-btn.active {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .record-card {
            background: linear-gradient(135deg, #667eea, #764ba2);
            margin: 12px 16px;
            padding: 14px;
            border-radius: 28px;
            text-align: center;
            color: white;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }
        
        .record-card span { font-size: 24px; }
        .record-card div { font-size: 13px; font-weight: bold; }

        .time-display {
            font-size: 28px;
            font-family: monospace;
            font-weight: bold;
            text-align: center;
            padding: 6px;
            color: #667eea;
            margin: 2px 16px;
        }

        .reminder-card {
            background: white;
            border-radius: 24px;
            padding: 8px 12px;
            margin-bottom: 8px;
            display: flex;
            align-items: center;
            gap: 8px;
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);
            border: 1px solid #f0f0f0;
        }

        .mic-icon {
            width: 40px;
            height: 40px;
            background: #fef3c7;
            border-radius: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 20px;
            position: relative;
            flex-shrink: 0;
        }

        .alarm-badge {
            position: absolute;
            bottom: -2px;
            right: -4px;
            background: #f97316;
            color: white;
            font-size: 8px;
            border-radius: 20px;
            padding: 1px 4px;
        }

        .reminder-info { flex: 1; }
        .reminder-title { font-size: 13px; font-weight: 600; color: #1f2937; }
        .reminder-time { font-size: 9px; color: #6b7280; display: flex; gap: 6px; margin-top: 2px; }

        .action-btn {
            width: 28px;
            height: 28px;
            border-radius: 20px;
            background: #f9fafb;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            font-size: 12px;
            border: 1px solid #e5e7eb;
        }

        .bottom-nav {
            background: white;
            display: flex;
            justify-content: space-around;
            padding: 6px 12px 10px;
            border-top: 1px solid #e5e7eb;
            margin-top: auto;
        }

        .nav-item {
            text-align: center;
            cursor: pointer;
            color: #9ca3af;
            padding: 4px 8px;
            border-radius: 30px;
            font-size: 11px;
        }
        .nav-item.active { color: #667eea; background: rgba(102,126,234,0.1); }
        .nav-icon { font-size: 18px; }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.7);
            justify-content: center;
            align-items: center;
            z-index: 1100;
        }

        .modal-content {
            background: white;
            border-radius: 32px;
            width: 85%;
            max-width: 300px;
            padding: 20px;
        }

        .btn {
            padding: 8px 16px;
            border: none;
            border-radius: 40px;
            font-size: 12px;
            cursor: pointer;
            margin: 4px;
            font-weight: 600;
        }
        .btn-primary { background: linear-gradient(135deg, #667eea, #764ba2); color: white; }
        .btn-secondary { background: #f3f4f6; color: #374151; }

        .wave-animation {
            height: 30px;
            display: flex;
            justify-content: center;
            gap: 4px;
            margin: 10px 0;
        }
        .wave-bar {
            width: 4px;
            height: 15px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            border-radius: 2px;
            animation: wave 0.5s ease infinite alternate;
        }
        @keyframes wave { 0% { height: 10px; } 100% { height: 25px; } }

        .record-time {
            font-size: 28px;
            font-family: monospace;
            text-align: center;
            color: #667eea;
            font-weight: bold;
        }

        .toast {
            position: fixed;
            bottom: 70px;
            left: 50%;
            transform: translateX(-50%);
            background: #1f2937;
            color: white;
            padding: 6px 12px;
            border-radius: 40px;
            font-size: 11px;
            z-index: 2000;
            animation: fadeOut 2s forwards;
        }
        @keyframes fadeOut { 0% { opacity: 1; } 70% { opacity: 1; } 100% { opacity: 0; visibility: hidden; } }

        .empty-state {
            text-align: center;
            padding: 40px 20px;
            color: #9ca3af;
            font-size: 12px;
        }

        .settings-item {
            padding: 10px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-bottom: 1px solid #f0f0f0;
            cursor: pointer;
            font-size: 13px;
        }
        
        .ringtone-option {
            padding: 8px 16px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            cursor: pointer;
            border-bottom: 1px solid #f0f0f0;
            font-size: 12px;
        }
        .ringtone-option.active { background: rgba(102,126,234,0.1); }

        .switch {
            position: relative;
            display: inline-block;
            width: 40px;
            height: 20px;
        }
        .switch input { opacity: 0; width: 0; height: 0; }
        .slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background-color: #cbd5e1;
            transition: 0.2s;
            border-radius: 20px;
        }
        .slider:before {
            position: absolute;
            content: "";
            height: 16px;
            width: 16px;
            left: 2px;
            bottom: 2px;
            background-color: white;
            transition: 0.2s;
            border-radius: 50%;
        }
        input:checked + .slider { background: linear-gradient(135deg, #667eea, #764ba2); }
        input:checked + .slider:before { transform: translateX(20px); }

        .alarm-screen {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0,0,0,0.9);
            z-index: 2000;
            justify-content: center;
            align-items: center;
        }
        
        .alarm-card {
            background: white;
            border-radius: 40px;
            padding: 24px;
            text-align: center;
            max-width: 280px;
        }

        .repeat-option {
            display: inline-block;
            padding: 4px 10px;
            margin: 3px;
            background: #f3f4f6;
            border-radius: 20px;
            cursor: pointer;
            font-size: 10px;
        }
        .repeat-option.selected {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }
        
        input, select {
            font-size: 12px;
            padding: 8px;
            border-radius: 24px;
            border: 1px solid #e5e7eb;
            width: 100%;
            margin: 6px 0;
        }
        
        .version-info {
            text-align: center;
            font-size: 9px;
            color: #9ca3af;
            padding: 12px;
        }
    </style>
</head>
<body>
<div class="app-container">
    <div class="screen">
        <div id="homeContent">
            <div class="status-bar">
                <span id="currentTime">--:--</span>
                <span id="ringtoneDisplay">🔔 iPhone</span>
            </div>
            <div class="app-bar">
                <span class="app-title">🎙️ Voice Reminder</span>
                <div style="display:flex;gap:4px;">
                    <span class="lang-btn" onclick="setLang('ar')">ع</span>
                    <span class="lang-btn" onclick="setLang('en')">EN</span>
                </div>
            </div>
            <div class="time-display" id="largeTime">--:--:--</div>
            <div class="record-card" onclick="openRecord()">
                <span>🎤</span>
                <div id="recordText">New Reminder</div>
            </div>
            <div id="remindersList" style="padding:0 16px;"></div>
            <div class="bottom-nav">
                <div class="nav-item active" onclick="switchTab(0)"><div class="nav-icon">🏠</div><div>Home</div></div>
                <div class="nav-item" onclick="switchTab(1)"><div class="nav-icon">📋</div><div>List</div></div>
                <div class="nav-item" onclick="switchTab(2)"><div class="nav-icon">⚙️</div><div>Settings</div></div>
            </div>
        </div>
        <div id="settingsContent" style="display:none;">
            <div class="status-bar"><span>⚙️</span><span>Settings</span></div>
            <div class="app-bar"><span class="back-btn" onclick="closeSettings()" style="cursor:pointer;">←</span><span class="app-title">Settings</span><span></span></div>
            
            <!-- رنات متعددة مع اهتزاز -->
            <div style="background:#fef9e7; margin:8px 12px; border-radius:24px; overflow:hidden;">
                <div style="padding:10px 16px; background:linear-gradient(135deg, #667eea, #764ba2); color:white; font-size:12px; font-weight:bold;">🎵 Ringtone + Vibration</div>
                <div class="ringtone-option" onclick="selectRingtone('iphone')"><span>📱🔔 iPhone</span><span id="iphoneCheck">✅</span></div>
                <div class="ringtone-option" onclick="selectRingtone('samsung')"><span>📱⭐ Samsung</span><span id="samsungCheck" style="display:none;">✅</span></div>
                <div class="ringtone-option" onclick="selectRingtone('classic')"><span>🔔 Classic</span><span id="classicCheck" style="display:none;">✅</span></div>
                <div class="ringtone-option" onclick="selectRingtone('emergency')"><span>🚨 Emergency</span><span id="emergencyCheck" style="display:none;">✅</span></div>
            </div>
            
            <div class="settings-item" onclick="testRingtone()"><span>🔊 Test Ringtone</span><span>▶️</span></div>
            <div class="settings-item"><span>🔔 Notifications</span><label class="switch"><input type="checkbox" id="notifToggle" onchange="toggleNotif()"><span class="slider"></span></label></div>
            <div class="settings-item" onclick="clearAll()"><span>🗑️ Delete All</span><span>⚠️</span></div>
            <div class="version-info">Voice Reminder v2.0 | 4 Ringtones + Vibration</div>
        </div>
    </div>
</div>

<!-- مودالات -->
<div id="recordModal" class="modal"><div class="modal-content"><h3 style="font-size:16px;">🎤 New Reminder</h3><div class="wave-animation"><div class="wave-bar"></div><div class="wave-bar"></div><div class="wave-bar"></div></div><div class="record-time" id="recTime">0:00</div><div style="display:flex;gap:8px;justify-content:center;"><button class="btn btn-primary" onclick="startRec()" id="startRecBtn">🎙️ Record</button><button class="btn btn-secondary" onclick="stopRec()" id="stopRecBtn" style="display:none;">⏹️ Stop</button></div><input type="text" id="reminderTitle" placeholder="Title"><div><h4 style="font-size:12px;margin:8px 0;">⏰ Alarm</h4><input type="time" id="alarmTime"><div><div class="repeat-option" onclick="setRepeat('none')" id="repNone">Once</div><div class="repeat-option" onclick="setRepeat('daily')" id="repDaily">Daily</div></div></div><button class="btn btn-primary" onclick="saveReminder()" style="width:100%;">💾 Save</button><button class="btn btn-secondary" onclick="closeRecordModal()" style="width:100%;">Cancel</button></div></div>
<div id="alarmScreen" class="alarm-screen"><div class="alarm-card"><div style="font-size:40px;">🔔</div><h3 id="alarmTitle">Time's up!</h3><p id="alarmMsg"></p><div style="margin-top:12px;"><button class="btn btn-secondary" onclick="snoozeAlarm()">⏸️ Snooze</button><button class="btn btn-primary" onclick="closeAlarm()">✅ Done</button></div></div></div>

<script>
// بيانات
let mediaRecorder, chunks=[], blob, timer, sec=0, audioUrl;
let reminders=JSON.parse(localStorage.getItem('rem')||'[]');
let settings=JSON.parse(localStorage.getItem('set')||'{"notif":true,"ringtone":"iphone","lang":"en"}');
let ringInterval=null, pendingAlarm=null, activeTimeouts=[];
let currentRepeat='none', currentAlarmTime='';
let lang=settings.lang;

const t={ar:{rec:"تسجيل جديد",empty:"📭 لا توجد تذكيرات\nاضغط للتسجيل",del:"حذف الكل؟"},en:{rec:"New Reminder",empty:"📭 No reminders\nTap to record",del:"Delete all?"}};
function tr(k){return t[lang]?.[k]||t.en[k];}

// ========== الرنات والاهتزاز ==========
function playIPhoneRingtone(){try{let ctx=new AudioContext();[880,880,1046,880,1318,880,1046,880].forEach((f,i)=>{let o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.type='sine';o.frequency.value=f;g.gain.value=0.3;o.start(ctx.currentTime+i*0.3);g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+i*0.3+0.5);o.stop(ctx.currentTime+i*0.3+0.5);});if(navigator.vibrate)navigator.vibrate([200,100,200]);}catch(e){}}
function playSamsungRingtone(){try{let ctx=new AudioContext();[523,587,659,698,784,880,784,698,659,587,523].forEach((f,i)=>{let o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.type='triangle';o.frequency.value=f;g.gain.value=0.3;o.start(ctx.currentTime+i*0.2);g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+i*0.2+0.4);o.stop(ctx.currentTime+i*0.2+0.4);});if(navigator.vibrate)navigator.vibrate([300,150,300]);}catch(e){}}
function playClassicRingtone(){try{let ctx=new AudioContext();[880,880,880].forEach((f,i)=>{let o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.frequency.value=f;g.gain.value=0.4;o.start(ctx.currentTime+i*0.5);g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+i*0.5+0.7);o.stop(ctx.currentTime+i*0.5+0.7);});if(navigator.vibrate)navigator.vibrate([300,200]);}catch(e){}}
function playEmergencyRingtone(){try{let ctx=new AudioContext();[880,880,1760,1760,880,880,1760,1760,1320,1320,880,880].forEach((f,i)=>{let o=ctx.createOscillator(),g=ctx.createGain();o.connect(g);g.connect(ctx.destination);o.type='sawtooth';o.frequency.value=f;g.gain.value=0.4;o.start(ctx.currentTime+i*0.25);g.gain.exponentialRampToValueAtTime(0.001,ctx.currentTime+i*0.25+0.45);o.stop(ctx.currentTime+i*0.25+0.45);});if(navigator.vibrate)navigator.vibrate([500,200,500]);}catch(e){}}
function playSelected(){let r=settings.ringtone;if(r==='iphone')playIPhoneRingtone();else if(r==='samsung')playSamsungRingtone();else if(r==='classic')playClassicRingtone();else playEmergencyRingtone();}
function selectRingtone(type){settings.ringtone=type;localStorage.setItem('set',JSON.stringify(settings));document.getElementById('iphoneCheck').style.display=type==='iphone'?'inline':'none';document.getElementById('samsungCheck').style.display=type==='samsung'?'inline':'none';document.getElementById('classicCheck').style.display=type==='classic'?'inline':'none';document.getElementById('emergencyCheck').style.display=type==='emergency'?'inline':'none';let names={iphone:'📱 iPhone',samsung:'⭐ Samsung',classic:'🔔 Classic',emergency:'🚨 Emergency'};document.getElementById('ringtoneDisplay').innerHTML=names[type];playSelected();}
function testRingtone(){playSelected();}
function startContinuous(){if(ringInterval)clearInterval(ringInterval);playSelected();ringInterval=setInterval(()=>{if(document.getElementById('alarmScreen').style.display==='flex')playSelected();else clearInterval(ringInterval);},2800);}
function stopContinuous(){if(ringInterval)clearInterval(ringInterval);ringInterval=null;}

function toggleNotif(){settings.notif=document.getElementById('notifToggle').checked;localStorage.setItem('set',JSON.stringify(settings));if(settings.notif&&Notification.permission==='default')Notification.requestPermission();}

// التسجيل
async function startRec(){try{let s=await navigator.mediaDevices.getUserMedia({audio:true});mediaRecorder=new MediaRecorder(s);chunks=[];mediaRecorder.ondataavailable=e=>chunks.push(e.data);mediaRecorder.onstop=()=>{blob=new Blob(chunks,{type:'audio/webm'});audioUrl=URL.createObjectURL(blob);s.getTracks().forEach(t=>t.stop());};mediaRecorder.start();sec=0;timer=setInterval(()=>{sec++;document.getElementById('recTime').innerText=Math.floor(sec/60)+':'+(sec%60).toString().padStart(2,'0');},1000);document.getElementById('startRecBtn').style.display='none';document.getElementById('stopRecBtn').style.display='inline-block';}catch(e){showToast('🎤 Microphone needed');}}
function stopRec(){if(mediaRecorder?.state==='recording'){mediaRecorder.stop();clearInterval(timer);}}
function saveReminder(){let title=document.getElementById('reminderTitle').value.trim();let time=document.getElementById('alarmTime').value;if(!title||!time||!blob){showToast('❌ Complete all fields');return;}let reader=new FileReader();reader.onloadend=()=>{reminders.unshift({id:Date.now(),title,audio:reader.result,alarm:{time,repeat:currentRepeat},created:Date.now()});localStorage.setItem('rem',JSON.stringify(reminders));loadReminders();closeRecordModal();rescheduleAll();showToast('✅ Saved');};reader.readAsDataURL(blob);}
function setRepeat(r){currentRepeat=r;document.querySelectorAll('.repeat-option').forEach(opt=>opt.classList.remove('selected'));if(r==='none')document.getElementById('repNone').classList.add('selected');else document.getElementById('repDaily').classList.add('selected');}
function openRecord(){document.getElementById('recordModal').style.display='flex';document.getElementById('reminderTitle').value='';document.getElementById('alarmTime').value='09:00';sec=0;document.getElementById('recTime').innerText='0:00';document.getElementById('startRecBtn').style.display='inline-block';document.getElementById('stopRecBtn').style.display='none';blob=null;}
function closeRecordModal(){document.getElementById('recordModal').style.display='none';if(mediaRecorder?.state==='recording')mediaRecorder.stop();if(timer)clearInterval(timer);}

// عرض التذكيرات
function loadReminders(){let c=document.getElementById('remindersList');if(!c)return;if(reminders.length===0){c.innerHTML=`<div class="empty-state">${tr('empty')}</div>`;return;}let h='';reminders.forEach((r,i)=>{h+=`<div class="reminder-card"><div class="mic-icon">🎙️<span class="alarm-badge">⏰</span></div><div class="reminder-info"><div class="reminder-title">${escapeHtml(r.title)}</div><div class="reminder-time"><span>${r.alarm.time}</span><span>${r.alarm.repeat==='daily'?'📆 Daily':'🔹 Once'}</span></div></div><div class="action-btn" onclick="playReminder(${i})">▶️</div><div class="action-btn" onclick="deleteReminder(${i})">🗑️</div></div>`;});c.innerHTML=h;}
function playReminder(i){let r=reminders[i];if(r.audio){let a=new Audio(r.audio);a.play();}}
function deleteReminder(i){if(confirm(tr('del'))){reminders.splice(i,1);localStorage.setItem('rem',JSON.stringify(reminders));loadReminders();rescheduleAll();showToast('🗑️ Deleted');}}

// التنبيهات
function getNextTime(time,repeat){let[h,m]=time.split(':').map(Number);let n=new Date(),t=new Date();t.setHours(h,m,0,0);if(repeat==='none'){if(t<=n)t.setDate(t.getDate()+1);return t;}else{while(t<=n)t.setDate(t.getDate()+1);return t;}}
function scheduleAlarms(){reminders.forEach(r=>{if(!r.alarm)return;let next=getNextTime(r.alarm.time,r.alarm.repeat);let delay=next-new Date();if(delay>0){let tid=setTimeout(()=>triggerAlarm(r),delay);activeTimeouts.push(tid);}});}
function rescheduleAll(){activeTimeouts.forEach(clearTimeout);activeTimeouts=[];scheduleAlarms();}
function triggerAlarm(r){if(!settings.notif)return;pendingAlarm=r;startContinuous();document.getElementById('alarmMsg').innerHTML=r.title;document.getElementById('alarmScreen').style.display='flex';if(Notification.permission==='granted')new Notification('🔔 Voice Reminder',{body:r.title});setTimeout(()=>{if(pendingAlarm&&r.audio){let a=new Audio(r.audio);a.play();}},1000);}
function closeAlarm(){stopContinuous();document.getElementById('alarmScreen').style.display='none';pendingAlarm=null;showToast('✅ Done');}
function snoozeAlarm(){stopContinuous();document.getElementById('alarmScreen').style.display='none';showToast('⏰ Snooze 5min');setTimeout(()=>{if(pendingAlarm){startContinuous();document.getElementById('alarmScreen').style.display='flex';setTimeout(()=>{if(pendingAlarm?.audio){let a=new Audio(pendingAlarm.audio);a.play();}},1000);}},300000);}

// الإعدادات
function openSettings(){document.getElementById('homeContent').style.display='none';document.getElementById('settingsContent').style.display='block';document.getElementById('notifToggle').checked=settings.notif;selectRingtone(settings.ringtone);}
function closeSettings(){document.getElementById('homeContent').style.display='block';document.getElementById('settingsContent').style.display='none';}
function clearAll(){if(confirm(tr('del'))){reminders=[];localStorage.setItem('rem','[]');loadReminders();activeTimeouts.forEach(clearTimeout);activeTimeouts=[];showToast('🗑️ All deleted');}}
function switchTab(i){document.querySelectorAll('.nav-item').forEach((it,idx)=>{if(idx===i)it.classList.add('active');else it.classList.remove('active');});if(i===2)openSettings();}
function setLanguage(l){lang=l;settings.lang=l;localStorage.setItem('set',JSON.stringify(settings));document.getElementById('recordText').innerText=tr('rec');loadReminders();}
function setLang(l){setLanguage(l);document.querySelectorAll('.lang-btn').forEach(btn=>btn.classList.remove('active'));event.target.classList.add('active');}

// أدوات
function showToast(m){let t=document.createElement('div');t.className='toast';t.innerText=m;document.body.appendChild(t);setTimeout(()=>t.remove(),2000);}
function updateClock(){let d=new Date();document.getElementById('currentTime').innerText=d.toLocaleTimeString([],{hour:'2-digit',minute:'2-digit'});document.getElementById('largeTime').innerText=d.toLocaleTimeString([],{hour:'2-digit',minute:'2-digit',second:'2-digit'});}
function escapeHtml(s){return s.replace(/[&<>]/g,function(m){if(m==='&')return'&amp;';if(m==='<')return'&lt;';if(m==='>')return'&gt;';return m;});}

// تهيئة
if(Notification.permission==='default')Notification.requestPermission();
setInterval(updateClock,1000);updateClock();loadReminders();rescheduleAll();setLanguage(settings.lang);
document.getElementById('notifToggle').checked=settings.notif;
selectRingtone(settings.ringtone);

// دوال عامة
window.startRec=startRec;window.stopRec=stopRec;window.saveReminder=saveReminder;window.openRecord=openRecord;window.closeRecordModal=closeRecordModal;
window.setRepeat=setRepeat;window.playReminder=playReminder;window.deleteReminder=deleteReminder;window.testRingtone=testRingtone;
window.toggleNotif=toggleNotif;window.clearAll=clearAll;window.switchTab=switchTab;window.closeSettings=closeSettings;
window.snoozeAlarm=snoozeAlarm;window.closeAlarm=closeAlarm;window.setLang=setLang;window.selectRingtone=selectRingtone;
</script>
</body>
	</html>
