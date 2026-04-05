<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>14676706</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style id="theme-style">
    body { margin: 0; font-family: "Segoe UI", Arial, sans-serif; background: #181818; color: #222; }
    .hidden { display: none; }
    /* Onboarding Modals */
    .modal-screen {
      position: fixed; top: 0; left: 0; width: 100vw; height: 100vh; z-index: 100;
      background: #161616;
      display: flex; align-items: center; justify-content: center;
    }
    .modal {
      background: #fff; min-width: 290px; border-radius: 12px; box-shadow: 0 6px 40px #000b;
      padding: 2.5rem 2rem 2rem 2rem; text-align: center;
    }
    .modal input { padding: 0.8rem 1rem; border-radius: 6px; border: 1px solid #aaa; margin-bottom: 1.5rem; width: 85%; font-size: 1rem;}
    .modal button { padding: 0.55rem 1.6rem; border-radius: 6px; border: none; background: #0a915e; color: #fff; font-size: 1rem; cursor: pointer; }
    .modal h2 { margin-top: 0; }
    .modal-error { color: #e02d29; min-height: 1.2em; margin-bottom: 0.5rem;}
    .wapp-main {
      width: 100vw; height: 100vh; display: flex; background: #131c21;
    }
    .sidebar {
      width: 85px; min-width: 85px; background: #222c32; color: #aaa; border-right: 1.5px solid #232d32; display: flex; flex-direction: column; align-items: center; padding: 0.6rem 0;
    }
    .sidebar h3 { color: #26cd6c; font-size: 0.9rem; margin: 10px 0 3px; }
    .sb-media-item {
      width: 54px; height: 54px; margin: 10px 0; border-radius: 13px;
      background: #343f44; display: flex; align-items: center; justify-content: center;
      cursor: pointer; font-size: 2rem; transition: background 0.1s;
      border: 2px solid transparent;
    }
    .sb-media-item:hover, .sb-media-item.selected { background: #25885d; color: #fff; border-color: #26cd6c;}
    .chatlist {
      width: 250px; background: #19222a; height: 100vh; overflow-y: auto; border-right: 1px solid #233233; flex-shrink: 0; display: flex; flex-direction: column;
    }
    .chatlist-header {
      display: flex; align-items: center; justify-content: space-between; padding: 1rem;
      background: #232d32; font-size: 1.1em; color: #26cd6c; border-bottom: 1px solid #252c29;
    }
    .chatlist-header .profile-ico { cursor: pointer; }
    .chatlist-tools button {
      border: none; background: none; color: #aaa; font-size: 1.23em; margin-left: 13px; cursor: pointer; transition: color 0.15s;
    }
    .chatlist-tools button:hover { color: #26cd6c; }
    .chatlist-contacts { flex-grow: 1; overflow-y: auto; }
    .contact {
      display: flex; align-items: center; cursor: pointer; padding: 0.8rem;
      border-bottom: 1px solid #203032; transition: background 0.17s;
    }
    .contact:hover, .contact.selected { background: #174c3c; color: #fff;}
    .contact-pic { width: 40px; height: 40px; background: #222; border-radius: 50%; font-size: 1.1rem; color: #fff;
      display: flex; align-items: center; justify-content: center; margin-right: 1.1rem; border: 1.5px solid #25885d;}
    .contact-data { flex-grow: 1;}
    .contact-number { font-size: 1.07em; font-weight: 500; }
    .contact-lastmsg { font-size: 0.92em; color: #65e682aa;}
    .chatarea {
      flex-grow: 1; height: 100vh; display: flex; flex-direction: column; background: #efeae2;
    }
    .chathead {
      padding: 0.7rem 1rem; background: #075e54; color: #fff; display: flex; align-items: center; justify-content: space-between;
      border-bottom: 1px solid #174c3c;
    }
    .chathead-left { display: flex; align-items: center; }
    .chathead-pic { width: 36px; height: 36px; border-radius: 50%; background: #234c4c;
      display: flex; align-items: center; justify-content: center; font-size: 1.1rem; color: #fff; margin-right: 14px;}
    .chathead-title { font-size: 1.1rem; cursor: pointer; }
    .chathead-sub { font-size: 0.9rem; color: #a8d9c4;}
    .chathead-buttons button { background: none; border: none; color: #fff; font-size: 1.15em; margin-left: 17px; cursor: pointer; }
    .chat-msglist {
      flex-grow: 1; overflow-y: auto; padding: 28px 12px 9px 12px; background: #efeae2;
      display: flex; flex-direction: column;
      }
    .msg { max-width: 61%; margin-bottom: 12px; padding: 0.7em 1em; border-radius: 7px; font-size: 1.06em; position: relative;}
    .msg.you { align-self: flex-end; background: #d5f0cf; }
    .msg.other { align-self: flex-start; background: #fff; }
    .msg .msg-meta { font-size: 0.82em; color: #226c6c; position: absolute; right: 12px; bottom: 3px;}
    .msg.media img, .msg.media video { max-width: 95%; border-radius: 6px; margin-top: 3px; }
    .chat-composer {
      display: flex; align-items: center; padding: 0.7rem 1rem; background: #f5f5f5;
      border-top: 1px solid #cdd0cb;
    }
    .composer-left { display: flex; flex-shrink: 0;}
    .composer-btn { background: none; border: none; font-size: 1.3em; color: #21836e; margin-right: 9px; cursor: pointer;}
    .composer-txt { flex-grow: 1; padding: 0.7em 1em; font-size: 1em; border-radius: 20px; border: 1.5px solid #bbb;}
    .composer-right { display: flex; align-items: center;}
    .composer-voice { background: #25d366; color: #fff; border-radius: 50%; padding: 10px; font-size: 1.38em; border: none; margin-left: 10px; cursor: pointer;}
    @media (max-width: 900px) {
      .chatlist { width: 110px; }
      .wapp-main { flex-direction: column; }
    }
    #profile-modal {
      position: fixed; top:0; left: 0; width: 100vw; height: 100vh; z-index: 200; display:none;
      background: rgba(13,32,24,0.66); align-items: center; justify-content: center;
    }
    #profile-card {
      min-width: 260px; background: #fff; border-radius: 10px; box-shadow: 0 2px 24px #000a; padding: 2.1rem 1.7rem; text-align: center;
      display: flex; flex-direction: column; align-items: center;
    }
    #profile-card .pic { width: 68px; height: 68px; border-radius: 25px; background: #26cd6c; margin: 0 auto 15px auto;
      color: #fff; display: flex; align-items: center; justify-content: center; font-size: 2.15em;}
    #profile-card .grname { font-size: 1.12em; font-weight: bold; margin-bottom: 6px;}
    #profile-card .grnum { font-size: 1em; color: #0a915e;}
    #profile-card hr { margin: 2px 0 19px 0;}
    #profile-card .profile-opt { font-size: 1em; margin: 14px 0; display: flex; align-items: center; gap: 11px;}
    #close-profile { padding: 0.29em 1.1em; border-radius: 6px; background: #d32f2f; color: #fff; border: none; font-size: 1em; margin-top: 9px; cursor: pointer;}
    /* Dark mode */
    .dark body { color: #eee; background: #101e22;}
    .dark .sidebar, .dark .chatlist, .dark .chatlist-header, .dark #profile-card { background: #172625; color: #eee;}
    .dark .chatlist { border-right: 1px solid #20552a;}
    .dark .chatlist-header { background: #1f3328;}
    .dark .chatarea, .dark .chat-msglist { background: #18261b;}
    .dark .chathead { background: #154e4f;}
    .dark .chat-composer, .dark .composer-txt { background: #233826; color: #eee;}
    .dark #settings-content { background: #132625; color: #eee;}
    .dark .modal { background: #193423;}
    .dark .msg.other { background: #2a5234;}
    .dark .msg.you { background: #115b1f;}
  </style>
</head>
<body>
<!-- Password modal -->
<div id="screen-pw" class="modal-screen"><div class="modal">
    <h2>Password</h2>
    <form onsubmit="return pwStep()">
      <input id="pw-in" type="password" maxlength="25" autofocus placeholder="Enter secret password" />
      <div class="modal-error" id="pw-err"></div>
      <button type="submit">Next</button>
    </form>
</div></div>
<!-- Name modal -->
<div id="screen-name" class="modal-screen hidden"><div class="modal">
    <h2>Your Name</h2>
    <form onsubmit="return nameStep()">
      <input id="name-in" type="text" maxlength="25" autofocus placeholder="Enter your name" autocomplete="off" />
      <div class="modal-error" id="name-err"></div>
      <button type="submit">Next</button>
    </form>
</div></div>
<!-- Number modal -->
<div id="screen-num" class="modal-screen hidden"><div class="modal">
    <h2>Your Number</h2>
    <form onsubmit="return numStep()">
      <input id="num-in" type="tel" maxlength="15" autofocus placeholder="Enter your number (digits only)" autocomplete="off" />
      <div class="modal-error" id="num-err"></div>
      <button type="submit">Finish</button>
    </form>
</div></div>
<!-- WhatsApp-like UI -->
<div id="main-app" class="wapp-main hidden">
  <!-- Left sidebar -->
  <div class="sidebar">
    <h3>Photos</h3>
    <div class="sb-media-item" onclick="showMedia('photo')">📷</div>
    <h3>Videos</h3>
    <div class="sb-media-item" onclick="showMedia('video')">🎥</div>
  </div>
  <!-- Chat list -->
  <div class="chatlist">
    <div class="chatlist-header">
      <span class="profile-ico" onclick="openProfile()">
        <span id="profile-ico-circle">👤</span>
      </span>
      <div class="chatlist-tools">
        <button title="Add Contact" onclick="addContact()">
          <span>➕</span>
        </button>
        <button title="Make Group" onclick="makeGroup()">
          <span>👥</span>
        </button>
      </div>
    </div>
    <div class="chatlist-contacts" id="chats-list">
    </div>
  </div>
  <!-- Chat section -->
  <div class="chatarea">
    <div class="chathead" id="chat-head">
      <div class="chathead-left">
        <div class="chathead-pic" id="chat-pic">👤</div>
        <div>
          <div class="chathead-title" id="chat-title" onclick="openProfile(true)">Contact</div>
          <div class="chathead-sub" id="chat-status"></div>
        </div>
      </div>
      <div class="chathead-buttons">
        <button title="Call" onclick="chatCall()">
          📞
        </button>
        <button title="Video Call" onclick="chatVideoCall()">
          🎥
        </button>
      </div>
    </div>
    <div class="chat-msglist" id="msg-list">
      <div style="text-align:center;color:#999;font-size:1.1em;margin-top:60px;">Choose a chat or add a contact</div>
    </div>
    <form class="chat-composer" onsubmit="sendMsg(event)">
      <div class="composer-left">
        <label class="composer-btn" title="Attach Photo">
          <input type="file" accept="image/*" style="display:none" onchange="sendMedia(event,'photo')" />
          📷
        </label>
        <label class="composer-btn" title="Attach Video">
          <input type="file" accept="video/*" style="display:none" onchange="sendMedia(event,'video')" />
          🎥
        </label>
      </div>
      <input id="composer-txt" class="composer-txt" type="text" placeholder="Type a message" autocomplete="off" disabled />
      <div class="composer-right">
        <button type="button" class="composer-voice" title="Send Voice Message" onclick="sendVoice()" disabled>🎤</button>
        <button type="submit" style="display:none"></button>
      </div>
    </form>
  </div>
</div>
<!-- Profile Drawer -->
<div id="profile-modal"><div id="profile-card">
  <div class="pic">👤</div>
  <div class="grname" id="profcard-name">Name</div>
  <div class="grnum" id="profcard-num">+0</div>
  <hr style="width:65%">
  <div class="profile-opt">
    <label style="cursor:pointer"><input type="checkbox" id="prof-dark-mode" onchange="toggleTheme()" style="transform:scale(1.24); margin-right:8px;"> Dark mode</label>
  </div>
  <button id="close-profile" onclick="closeProfile()">Close</button>
</div></div>
<script>
/* ---------- Onboarding step logic ---------- */
let thisUser={name:"", num:""}, darkMode=false;
const SECRET_PW="Hedayat";
function pwStep() {
  const v=document.getElementById("pw-in").value;
  if (v!==SECRET_PW) {
    document.getElementById("pw-err").textContent="Wrong password";
    document.getElementById("pw-in").value="";
    return false;
  }
  document.getElementById("screen-pw").classList.add("hidden");
  document.getElementById("screen-name").classList.remove("hidden");
  setTimeout(()=>document.getElementById("name-in").focus(),90);
  return false;
}
function nameStep() {
  const v=document.getElementById("name-in").value.trim();
  if(!v) { document.getElementById("name-err").textContent="Enter your name."; return false; }
  thisUser.name=v; document.getElementById("screen-name").classList.add("hidden");document.getElementById("screen-num").classList.remove("hidden");
  setTimeout(()=>document.getElementById("num-in").focus(),90);return false;
}
function numStep() {
  let v=document.getElementById("num-in").value.trim().replace(/\D/g,"");
  if(!v){document.getElementById("num-err").textContent="Digits only.";return false;}
  if(v.length<3||v.length>15){document.getElementById("num-err").textContent="Number 3~15 digits.";return false;}
  thisUser.num=v;
  document.getElementById("screen-num").classList.add("hidden");
  initApp();
  return false;
}
/* ------------ Demo App Data ---------------- */
let contacts=[
  {num:'129203101',name:'Ahmad',msgs:[
    {from:'other',type:'text',val:'Hey! How are you?','time':'09:50'},
    {from:'you',type:'text',val:'Hi Ahmad! I am fine 😊',time:'09:52'},
    {from:'other',type:'text',val:'Check this photo:',time:'09:54'},
    {from:'other',type:'photo',val:'https://images.unsplash.com/photo-1544005313-94ddf0286df2?auto=format&fit=facearea&w=200&h=200&q=80',time:'09:54'},
    {from:'you',type:'text',val:'Nice!',time:'09:54'},
  ]},
  {num:'139209636',name:'Sara',msgs:[
    {from:'other',type:'text',val:'Morning!',time:'08:30'},
    {from:'you',type:'photo',val:'https://images.unsplash.com/photo-1511367461989-f85a21fda167?auto=format&fit=facearea&w=200&h=200&q=80',time:'08:31'},
  ]},
  {num:'150993637',name:'Hedayat',msgs:[
    {from:'you',type:'text',val:'Secret room? 🔒',time:'00:12'}
  ]}
], selContact=null;
function initApp() {
  document.getElementById("main-app").classList.remove("hidden");
  document.getElementById("chat-title").textContent="Choose Chat";
  document.getElementById("chat-pic").textContent="👤";
  document.getElementById("composer-txt").disabled=true;
  document.querySelector('.composer-voice').disabled=true;
  renderContacts();
}
function renderContacts() {
  let s=`<div style="padding:14px 9px;font-size:1em;color:#65e68299;">Chats</div>`;
  for(let c of contacts) {
    s+=`<div class="contact${selContact&&selContact.num===c.num?' selected':''}" onclick="selectContact('${c.num}')">
    <span class="contact-pic">${c.name[0]||"👤"}</span>
    <span class="contact-data">
      <div class="contact-number">${c.name||c.num}</div>
      <div class="contact-lastmsg">${c.msgs.length?c.msgs[c.msgs.length-1].val.slice(0,24):""}</div>
    </span>
    </div>`;
  }
  document.getElementById("chats-list").innerHTML=s;
}
function selectContact(num) {
  selContact=contacts.find(c=>c.num==num);
  document.querySelectorAll('.contact').forEach(d=>d.classList.remove('selected'));
  renderContacts();
  if(selContact) {
    document.getElementById("chat-title").textContent=selContact.name;
    document.getElementById("chathead-sub").textContent="online";
    document.getElementById("chat-pic").textContent = selContact.name[0]||"👤";
    document.getElementById("composer-txt").disabled=false;
    document.querySelector('.composer-voice').disabled=false;
    renderMsgs(selContact.msgs);
  }
}
function renderMsgs(msgs) {
  let s="";
  for(let m of msgs) if(m.type==="text")
    s+=`<div class="msg ${m.from}">${m.val}<span class="msg-meta">${m.time||""}</span></div>`;
  else if(m.type==="photo")
    s+=`<div class="msg media ${m.from}"><img src="${m.val}" alt="photo"><span class="msg-meta">${m.time||""}</span></div>`;
  else if(m.type==="video")
    s+=`<div class="msg media ${m.from}"><video src="${m.val}" controls autoplay loop style="max-width:150px;max-height:80px"></video><span class="msg-meta">${m.time||""}</span></div>`;
  document.getElementById("msg-list").innerHTML=s||'<div style="color:#888; margin:24px;text-align:center;">No messages yet.</div>';
}
/* ---------- Profile Modal ------------ */
function openProfile(viewChat) {
  document.getElementById("profile-modal").style.display="flex";
  let n=viewChat && selContact ? selContact.name : thisUser.name;
  let num=viewChat && selContact ? selContact.num : thisUser.num;
  document.getElementById("profcard-name").textContent=n;
  document.getElementById("profcard-num").textContent="+"+num;
  document.getElementById("profile-card").querySelector(".pic").textContent=(n||"👤")[0];
  document.getElementById("prof-dark-mode").checked = darkMode;
}
function closeProfile() { document.getElementById("profile-modal").style.display="none"; }
function toggleTheme() {
  darkMode = document.getElementById("prof-dark-mode").checked;
  if(darkMode)
    document.documentElement.classList.add("dark");
  else
    document.documentElement.classList.remove("dark");
}
function addContact() {
  let n=prompt("New contact's name?");if(!n)return;
  let num=prompt("Contact's number? (digits only)");if(!/^\d{3,15}$/.test(num))return alert("Number 3~15 digits");
  if(contacts.some(c=>c.num==num)){alert("Number already exists.");return;}
  contacts.unshift({name:n,num,msgs:[{from:"other",type:"text",val:"Welcome to chat!",time:"10:00"}]});
  renderContacts();
}
function makeGroup() {
  alert("Group creation is a placeholder in this demo.");
}
function sendMsg(e){
  e.preventDefault();
  const inp=document.getElementById('composer-txt');
  let v=inp.value.trim();
  if(!v||!selContact)return;
  let now=new Date(), h=now.getHours(), m=now.getMinutes(), time = `${h.toString().padStart(2,"0")}:${m.toString().padStart(2,"0")}`;
  selContact.msgs.push({from:"you",type:"text",val:v,time});
  renderMsgs(selContact.msgs);
  inp.value="";
}
function sendMedia(e,type){
  if(!selContact || !e.target.files[0])return;
  let f=e.target.files[0];
  let reader=new FileReader();
  reader.onload=ev=>{
    let now=new Date(), h=now.getHours(), m=now.getMinutes(), time = `${h.toString().padStart(2,"0")}:${m.toString().padStart(2,"0")}`;
    selContact.msgs.push({from:"you",type,val:ev.target.result,time:time});
    renderMsgs(selContact.msgs);
  };
  reader.readAsDataURL(f);
}
function sendVoice(){
  if(!selContact)return;
  alert("Voice message is a placeholder in this demo.");
}
function chatCall(){if(!selContact)return;alert("Call feature is a placeholder in this demo.");}
function chatVideoCall(){if(!selContact)return;alert("Video call is a placeholder in this demo.");}
function showMedia(type){
  let list=[];
  for(let c of contacts)
    for(let m of c.msgs)
      if(m.type===type)
        list.push(m);
  if(!list.length) return alert("No "+type+"s found.");
  let s = `All ${type==="photo"?"photos":"videos"}:<br>`;
  for(let m of list)
    if(type==="photo")
      s+=`<img src="${m.val}" style="max-width:100px; display:inline-block;margin:6px;border-radius:10px;" />`;
    else
      s+=`<video src="${m.val}" style="width:100px;border-radius:10px;margin:6px;" controls></video>`;
  let div=document.createElement('div');
  div.innerHTML=`<div style="position:fixed;top:0;left:0;width:100vw;height:100vh;background:#111b;z-index:500;display:flex;align-items:center;justify-content:center;" onclick="this.remove()">
  <div style="background:#222;border-radius:16px;padding:30px 18px;max-width:90vw;max-height:85vh;overflow:auto;" onclick="event.stopPropagation()">${s}</div></div>`;
  document.body.appendChild(div);
}
window.onload=()=>{ 
  if(window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches) { darkMode=true; document.documentElement.classList.add("dark");}
};
</script>
</body>
</html>
