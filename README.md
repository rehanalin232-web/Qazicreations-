<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Qazicreations Social</title>
  <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: #111315; color: #f3f4f6; min-height: 100vh; }
    .container { max-width: 640px; margin: 0 auto; padding: 16px; }
    .card { background: #1a1d21; border: 1px solid #2b3036; border-radius: 14px; padding: 16px; margin-bottom: 14px; }
    h1, h2, h3 { margin-bottom: 10px; }
    input, textarea, select {
      width: 100%; background: #111315; color: #fff; border: 1px solid #343a40;
      border-radius: 10px; padding: 10px 12px; margin-bottom: 10px; font-size: 14px;
    }
    button {
      background: #16a34a; color: #fff; border: none; border-radius: 10px;
      padding: 10px 14px; font-weight: 600; cursor: pointer; font-size: 14px;
    }
    button:hover { opacity: 0.92; }
    button.secondary { background: #2b3036; color: #e5e7eb; }
    button.danger { background: #dc2626; }
    .nav { display: flex; gap: 8px; flex-wrap: wrap; margin-bottom: 14px; }
    .nav button { flex: 1; min-width: 85px; }
    .post-img, .post-vid { width: 100%; max-height: 420px; border-radius: 10px; margin: 10px 0; object-fit: cover; background: #000; }
    .meta { font-size: 12px; color: #9ca3af; margin-bottom: 8px; }
    .actions { display: flex; gap: 8px; align-items: center; margin-top: 8px; }
    .comment-box { margin-top: 10px; padding-top: 10px; border-top: 1px solid #2b3036; }
    .comment-item { font-size: 13px; background: #111315; padding: 8px 10px; border-radius: 8px; margin-bottom: 6px; }
    .chat-list { max-height: 340px; overflow-y: auto; display: flex; flex-direction: column; gap: 8px; margin-bottom: 10px; }
    .msg { background: #111315; border: 1px solid #2b3036; padding: 10px 12px; border-radius: 10px; }
    .msg.mine { background: #14532d; border-color: #166534; align-self: flex-end; max-width: 85%; }
    .hidden { display: none; }
    .status { font-size: 13px; color: #4ade80; margin-bottom: 10px; min-height: 18px; }
  </style>
</head>
<body>
  <div class="container">
    <div class="card">
      <h1>Qazicreations Social</h1>
      <div id="statusMsg" class="status"></div>

      <!-- Auth Section -->
      <div id="authSection">
        <h2>Login / Sign Up</h2>
        <input type="email" id="emailInput" placeholder="Email address" />
        <input type="password" id="passwordInput" placeholder="Password (min 6 chars)" />
        <input type="text" id="fullNameInput" placeholder="Full Name (for Sign Up)" />
        <div style="display:flex; gap:8px;">
          <button id="loginBtn" style="flex:1;">Login</button>
          <button id="signupBtn" class="secondary" style="flex:1;">Sign Up</button>
        </div>
      </div>

      <!-- Main App Section -->
      <div id="appSection" class="hidden">
        <div style="display:flex; justify-content:space-between; align-items:center; gap:8px; flex-wrap:wrap;">
          <div>
            <strong id="currentUserLabel">User</strong>
            <div class="meta" id="currentUserEmail"></div>
          </div>
          <button id="logoutBtn" class="secondary">Logout</button>
        </div>

        <div class="nav" style="margin-top:12px;">
          <button id="tabFeedBtn">Feed</button>
          <button id="tabChatBtn" class="secondary">Chat</button>
          <button id="tabProfileBtn" class="secondary">Profile</button>
        </div>
      </div>
    </div>

    <!-- Feed Tab -->
    <div id="feedTab" class="hidden">
      <div class="card">
        <h3>Create Post</h3>
        <textarea id="postContentInput" rows="3" placeholder="What's on your mind?"></textarea>
        <input type="file" id="postMediaInput" accept="image/*,video/*" />
        <button id="createPostBtn">Publish Post</button>
      </div>
      <div id="postsContainer"></div>
    </div>

    <!-- Chat Tab -->
    <div id="chatTab" class="hidden">
      <div class="card">
        <h3>Live Chat</h3>
        <div id="chatMessages" class="chat-list"></div>
        <div style="display:flex; gap:8px;">
          <input type="text" id="chatInput" placeholder="Write a message..." style="margin-bottom:0;" />
          <button id="sendChatBtn">Send</button>
        </div>
      </div>
    </div>

    <!-- Profile Tab -->
    <div id="profileTab" class="hidden">
      <div class="card">
        <h3>Edit Profile</h3>
        <img id="profileAvatarPreview" class="post-img hidden" style="max-width:140px; border-radius:50%;" />
        <input type="text" id="profileNameInput" placeholder="Display Name" />
        <textarea id="profileBioInput" rows="2" placeholder="Bio"></textarea>
        <label class="meta">Avatar Image (Avtars bucket)</label>
        <input type="file" id="avatarFileInput" accept="image/*" />
        <button id="saveProfileBtn">Save Profile</button>
      </div>
    </div>
  </div>

  <script>
    const SUPABASE_URL = "https://lbwbwoakhzygggggffmo.supabase.co";
    const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_9yhH7cghYacR5HXNz6xFdg_TJ53G1Ir";

    const sb = window.supabase.createClient(SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY);

    let currentUser = null;
    let chatChannel = null;

    const el = (id) => document.getElementById(id);
    const setStatus = (msg) => { el("statusMsg").textContent = msg || ""; };

    function switchTab(tab) {
      ["feedTab", "chatTab", "profileTab"].forEach((t) => el(t).classList.add("hidden"));
      ["tabFeedBtn", "tabChatBtn", "tabProfileBtn"].forEach((b) => el(b).classList.add("secondary"));
      el(tab).classList.remove("hidden");
      if (tab === "feedTab") { el("tabFeedBtn").classList.remove("secondary"); loadPosts(); }
      if (tab === "chatTab") { el("tabChatBtn").classList.remove("secondary"); loadMessages(); subscribeChat(); }
      if (tab === "profileTab") { el("tabProfileBtn").classList.remove("secondary"); loadProfile(); }
    }

    async function ensureUserRow(user, fullName = "") {
      if (!user) return;
      const nameVal = fullName || user.user_metadata?.full_name || user.email?.split("@")[0] || "User";
      await sb.from("users").upsert({
        id: user.id,
        email: user.email,
        full_name: nameVal
      }, { onConflict: "id" });
    }

    async function refreshSessionUI() {
      const { data } = await sb.auth.getSession();
      currentUser = data?.session?.user || null;

      if (currentUser) {
        await ensureUserRow(currentUser);
        el("authSection").classList.add("hidden");
        el("appSection").classList.remove("hidden");
        el("currentUserLabel").textContent = currentUser.user_metadata?.full_name || currentUser.email;
        el("currentUserEmail").textContent = currentUser.email;
        switchTab("feedTab");
      } else {
        el("authSection").classList.remove("hidden");
        el("appSection").classList.add("hidden");
        ["feedTab", "chatTab", "profileTab"].forEach((t) => el(t).classList.add("hidden"));
        if (chatChannel) { sb.removeChannel(chatChannel); chatChannel = null; }
      }
    }

    el("signupBtn").addEventListener("click", async () => {
      const
      
