<script setup lang="ts">
import {onMounted, ref, watch} from "vue";
import { start, cancel, onUrl, onInvalidUrl } from '@fabianlars/tauri-plugin-oauth';

import "./assets/main.css";
import {openUrl} from "@tauri-apps/plugin-opener";

let ws: WebSocket | null = null;

const channelName = ref<string>("");
const clientId = ref<string>("");
const clientSecret = ref<string>("");
const oauthToken = ref<string>("");
const broadcasterId = ref<string>("");

async function startChatListener() {
  if (!oauthToken.value || !broadcasterId.value) {
    console.error("Missing OAuth token or broadcaster ID");
    return;
  }

  ws = new WebSocket("wss://eventsub.wss.twitch.tv/ws");

  ws.onopen = () => {
    console.log("Connected to Twitch EventSub WebSocket");
  };

  ws.onmessage = async (event) => {
    const msg = JSON.parse(event.data);

    // 1. Session welcome message → register subscription
    if (msg.metadata?.message_type === "session_welcome") {
      const sessionId = msg.payload.session.id;

      await subscribeToChat(sessionId);
    }

    // 2. Incoming event
    if (msg.metadata?.message_type === "notification") {
      const event = msg.payload.event;

      const text = event?.message?.text;
      const username = event?.chatter_user_name;

      if (!text) return;

      console.log(`${username}: ${text}`);

      handleChatCommand(text);
    }
  };
}

async function subscribeToChat(sessionId: string) {
  const res = await fetch("https://api.twitch.tv/helix/eventsub/subscriptions", {
    method: "POST",
    headers: {
      "Authorization": `Bearer ${oauthToken.value}`,
      "Client-Id": clientId.value,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      type: "channel.chat.message",
      version: "1",
      condition: {
        broadcaster_user_id: broadcasterId.value,
        user_id: broadcasterId.value
      },
      transport: {
        method: "websocket",
        session_id: sessionId
      }
    }),
  });

  const data = await res.json();

  console.log("EVENTSUB RESPONSE:", JSON.stringify(data, null, 2));

  if (!res.ok) {
    console.error("SUBSCRIPTION FAILED:", data);
  }
}

async function handleChatCommand(text: string) {
  if (!text.startsWith("!say ")) return;

  const message = text.replace("!say ", "").trim();
  if (!message) return;

  await speakWithVoiceVox(message);
}

async function speakWithVoiceVox(text: string) {
  try {
    const speaker = "3";

    const queryRes = await fetch(
        `http://127.0.0.1:50021/audio_query?text=${encodeURIComponent(text)}&speaker=${speaker}`,
        { method: "POST" }
    );

    const query = await queryRes.json();

    const synthRes = await fetch(
        `http://127.0.0.1:50021/synthesis?speaker=${speaker}`,
        {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(query),
        }
    );

    const audioBlob = await synthRes.blob();
    const audioUrl = URL.createObjectURL(audioBlob);

    const audio = new Audio(audioUrl);
    audio.play();
  } catch (err) {
    console.error("VoiceVox error:", err);
  }
}

async function oauth() {
  try {
    const port = await start({ ports: [1421] });
    console.log(`OAuth server started on port ${port}`);

    const redirectUri = "http://localhost:1421/auth";

    const scope = [
      "chat:read",
      "channel:read:redemptions",
      "user:read:chat"
    ].join(" ");

    const url =
        `https://id.twitch.tv/oauth2/authorize` +
        `?client_id=${clientId.value}` +
        `&redirect_uri=${encodeURIComponent(redirectUri)}` +
        `&response_type=token` +
        `&scope=${encodeURIComponent(scope)}`;

    const authPromise = new Promise<string | null>((resolve) => {
      onUrl((url) => {
        console.log("Received OAuth URL:", url);

        try {
          const parsed = new URL(url);

          let token: string | null = null;

          if (parsed.hash) {
            const hash = parsed.hash.startsWith("#")
                ? parsed.hash.slice(1)
                : parsed.hash;

            token = new URLSearchParams(hash).get("access_token");
          }

          if (!token) {
            token = parsed.searchParams.get("access_token");
          }

          if (!token) {
            console.warn("No access_token found in redirect:", url);
            return;
          }

          oauthToken.value = token;
          resolve(token);

        } catch (err) {
          console.error("Failed to parse OAuth URL:", err);
        }
      });
    });

    await openUrl(url);

    const token = await authPromise;

    if (token) {
      console.log("OAuth token stored:", token);
    }

    await cancel(1421);
    console.log("OAuth server stopped");

  } catch (error) {
    console.error("Error starting OAuth flow:", error);
    try {
      await cancel(1421);
    } catch {}
  }
}

async function fetchBroadcasterId() {
  const res = await fetch("https://api.twitch.tv/helix/users", {
    headers: {
      "Authorization": `Bearer ${oauthToken.value}`,
      "Client-Id": clientId.value,
    }
  });

  const data = await res.json();

  broadcasterId.value = data.data[0].id;
}

async function testVoiceVox() {
  try {
    const text = "Hello, this is a VoiceVox test";

    const speaker = "3";

    const queryRes = await fetch(
        `http://127.0.0.1:50021/audio_query?text=${encodeURIComponent(text)}&speaker=${speaker}`,
        { method: "POST" }
    );

    if (!queryRes.ok) {
      throw new Error("audio_query failed");
    }

    const query = await queryRes.json();

    const synthRes = await fetch(
        `http://127.0.0.1:50021/synthesis?speaker=${speaker}`,
        {
          method: "POST",
          headers: {
            "Content-Type": "application/json",
          },
          body: JSON.stringify(query),
        }
    );

    if (!synthRes.ok) {
      throw new Error("synthesis failed");
    }

    const audioBlob = await synthRes.blob();
    const audioUrl = URL.createObjectURL(audioBlob);

    const audio = new Audio(audioUrl);
    audio.play();

  } catch (err) {
    console.error("VoiceVox error:", err);
  }
}

onMounted(() => {
  const saved = localStorage.getItem("app-config");

  if (!saved) return;

  const data = JSON.parse(saved);

  channelName.value = data.channelName || "";
  clientId.value = data.clientId || "";
  clientSecret.value = data.clientSecret || "";
  oauthToken.value = data.oauthToken || "";
  broadcasterId.value = data.broadcasterId || "";

  if (oauthToken.value && broadcasterId.value && clientId.value) {
    startChatListener();
  }
});

watch([channelName, clientId, clientSecret, oauthToken, broadcasterId], () => {
  localStorage.setItem("app-config", JSON.stringify({
    channelName: channelName.value,
    clientId: clientId.value,
    clientSecret: clientSecret.value,
    oauthToken: oauthToken.value,
    broadcasterId: broadcasterId.value,
  }));
}, { deep: true });
</script>

<template>
  <main class="p-10 bg-neutral-800 min-h-screen text-neutral-100">
    <div class="flex flex-col items-center">
      <h1 class="text-3xl mb-5">Neeki Twitch Chat TTS</h1>

      <div class="border-2 p-3 rounded border-neutral-600 mb-2">
        <h2 class="text-2xl">Setup</h2>

        <div>
          <label for="channel-name-input">1. Set your channel name, which is just your twitch account name!</label>
          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded" id="channel-name-input" v-model="channelName" placeholder="Channel Name" />
        </div>

        <div>
          <div>2. You need to registher this app so it can read your chat and redeems!</div>
          <div class="pl-5">
            <div>a. Visit <a target="_blank" href="https://dev.twitch.tv/console">https://dev.twitch.tv/console</a> and log in.</div>
            <div>b. Click on the menu point “Applications”</div>
            <div>c. Click on “+ Register Your Application”</div>
            <div>d. Enter any identifiable name into the field “Name”</div>
            <div>e. Enter “http://localhost:1420/auth” into the field “OAuth Redirect URLs”.</div>
            <div>f. Enter “Application Integration” into the field “Category”</div>
            <div>g. As “Client Type” set “Confidential”</div>
            <div>h. Click on “Create”</div>
            <div>i. You will be redirected to a page where you see your newly created application. Click on “Manage”</div>
          </div>
        </div>

        <div>
          <label for="channel-name-input">3. Copy the text inside the field titled “Client ID” into here!</label>
          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded" id="client-id-input" v-model="clientId" placeholder="Client ID" />
        </div>

        <div>
          <label for="channel-name-input">4. At the bottom of this page, you'll see a button labeled "New Secret".
            Press it and a text string similar to your Client ID will be displayed. Copy this and set it as TWITCH_CLIENT_SECRET into here!</label>
          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded" id="client-secret-input" v-model="clientSecret" placeholder="Client Secret" />
        </div>

        <form class="" @submit.prevent="oauth">
          <div>
            <button class="cursor-pointer" type="submit">5. Authenticate with Twitch</button>
          </div>

          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded" id="oauth-input" v-model="oauthToken" placeholder="Oauth Token" />
        </form>

        <form class="cursor-pointer" @submit.prevent="fetchBroadcasterId">
          <div>
            <button type="submit">6. Fetch Broadcaster ID</button>
          </div>
          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded" id="broadcaster-id-input" v-model="broadcasterId" placeholder="Broadcaster ID" />
        </form>
      </div>

      <div class="border-2 p-3 rounded border-neutral-600 mb-2">
        <h2 class="text-2xl">Configuration</h2>
      </div>

      <div class="border-2 p-3 rounded border-neutral-600 mb-2">
        <h2 class="text-2xl">Testing</h2>

        <button @click="testVoiceVox">
          voicevox test
        </button>
      </div>
    </div>


  </main>
</template>

<style scoped>

</style>