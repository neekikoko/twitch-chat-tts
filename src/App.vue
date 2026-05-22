<script setup lang="ts">
import {onMounted, ref, watch} from "vue";
import { start, cancel, onUrl } from '@fabianlars/tauri-plugin-oauth';

import "./assets/main.css";
import {openUrl} from "@tauri-apps/plugin-opener";

let ws: WebSocket | null = null;

const channelName = ref<string>("");
const clientId = ref<string>("");
const oauthToken = ref<string>("");
const broadcasterId = ref<string>("");
const command = ref<string>("");
const speakerId = ref<string>("3");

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
  if (!command.value || !text.startsWith(command.value + " ")) return;

  const message = text.replace(command.value + " ", "").trim();
  if (!message) return;

  await speakWithVoiceVox(message);
}

async function speakWithVoiceVox(text: string) {
  try {
    const speaker =  speakerId.value;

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

      await fetchBroadcasterId();
      console.log("Broadcaster ID fetched:", broadcasterId.value);

      localStorage.setItem("app-config", JSON.stringify({
        channelName: channelName.value,
        clientId: clientId.value,
        oauthToken: oauthToken.value,
        broadcasterId: broadcasterId.value,
        command: command.value,
        speakerId: speakerId.value,
      }));

      window.location.reload();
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

async function resetApp() {
  // Clear all refs
  channelName.value = "";
  clientId.value = "";
  oauthToken.value = "";
  broadcasterId.value = "";
  command.value = "!say";
  speakerId.value = "3";

  // Clear localStorage
  localStorage.removeItem("app-config");

  // Optionally reload to ensure everything is clean
  window.location.reload();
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

    const speaker = speakerId.value;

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

  channelName.value = data.channelName ?? "";
  clientId.value = data.clientId ?? "";
  oauthToken.value = data.oauthToken ?? "";
  broadcasterId.value = data.broadcasterId ?? "";
  command.value = data.command ?? "!say";
  speakerId.value = data.speakerId ?? "3";

  if (oauthToken.value && broadcasterId.value && clientId.value) {
    startChatListener();
  }
});

watch([channelName, clientId, command, speakerId, oauthToken, broadcasterId], () => {
  localStorage.setItem("app-config", JSON.stringify({
    channelName: channelName.value,
    clientId: clientId.value,
    oauthToken: oauthToken.value,
    broadcasterId: broadcasterId.value,
    command: command.value,
    speakerId: speakerId.value,
  }));
}, { deep: true });
</script>

<template>
  <main class="p-10 bg-neutral-800 min-h-screen text-neutral-100">
    <div class="flex flex-col items-center">
      <div class="border-2 p-3 rounded border-neutral-600 mb-2 w-full">
        <h2 class="text-2xl mb-5">Setup</h2>

        <div class="mb-3">
          <label class="mr-2" for="channel-name-input">1. Set your channel name, which is just your twitch account name!</label>
          <input class="p-1 bg-neutral-200 text-neutral-900 mb-1 rounded" id="channel-name-input" v-model="channelName" placeholder="Channel Name" />
        </div>

        <div class="mb-3">
          <div>2. You need to registher this app so it can read your chat and redeems!</div>
          <div class="pl-5">
            <div>a. Visit <a class="text-blue-300" target="_blank" href="https://dev.twitch.tv/console">https://dev.twitch.tv/console</a> and log in.</div>
            <div>b. Click on the menu point “Applications”</div>
            <div>c. Click on “+ Register Your Application”</div>
            <div>d. Enter any identifiable name into the field “Name”</div>
            <div>e. Enter “http://localhost:1421/auth” into the field “OAuth Redirect URLs”.</div>
            <div>f. Enter “Application Integration” into the field “Category”</div>
            <div>g. As “Client Type” set “Confidential”</div>
            <div>h. Click on “Create”</div>
            <div>i. You will be redirected to a page where you see your newly created application. Click on “Manage”</div>
          </div>
        </div>

        <div class="mb-3">
          <label class="mr-2" for="channel-name-input">3. Copy the text inside the field titled “Client ID” into here!</label>
          <input class="p-1 bg-neutral-200 text-neutral-900 mb-1 rounded" id="client-id-input" v-model="clientId" placeholder="Client ID" />
        </div>

        <form class="mb-3" @submit.prevent="oauth">
          4. <button class="cursor-pointer bg-blue-500 rounded p-2 mr-3" type="submit">Authenticate with Twitch</button>
          <span class="text-green-600" v-if="oauthToken">OAuth token is saved! </span>
          <span class="text-green-600" v-if="clientId">Broadcaster ID is valid! </span>
          <span class="text-green-600" v-if="oauthToken && clientId">You are good to go!</span>
          <input class="bg-neutral-200 text-neutral-900 mb-1 rounded hidden" id="oauth-input" v-model="oauthToken" placeholder="Oauth Token" />
        </form>

        <form class="hidden" @submit.prevent="fetchBroadcasterId">
          5. <button class="bg-blue-500 rounded p-2 cursor-pointer" type="submit">Fetch Broadcaster ID</button>
          <input class="hidden bg-neutral-200 text-neutral-900 mb-1 rounded" id="broadcaster-id-input" v-model="broadcasterId" placeholder="Broadcaster ID" />
        </form>
      </div>

      <div class="border-2 p-3 rounded border-neutral-600 mb-2 w-full">
        <h2 class="text-2xl mb-5">Configuration</h2>

        <div class="mb-3">
          <label class="mr-2" for="command-input">Set a command that should be used for tts! (leave empty to disable)</label>
          <input class="p-1 bg-neutral-200 text-neutral-900 mb-1 rounded" id="command-input" v-model="command" placeholder="!say" />
        </div>

        <div class="mb-3">
          <label class="mr-2" for="speaker-id-input">Set a VOICEVOX speaker ID</label>
          <input class="p-1 bg-neutral-200 text-neutral-900 mb-1 rounded" id="speaker-id-input" v-model="speakerId" placeholder="3" />
        </div>
      </div>

      <div class="border-2 p-3 rounded border-neutral-600 mb-2 w-full">
        <h2 class="text-2xl mb-5">Testing</h2>

        <button class="mb-3 mr-3 bg-blue-500 rounded p-2 cursor-pointer" @click="testVoiceVox">
          Let VOICEVOX read a dummy line
        </button>

        <button class="mb-3 bg-blue-500 rounded p-2 cursor-pointer" @click="resetApp">
          Reset All Settings
        </button>
      </div>
    </div>


  </main>
</template>

<style scoped>

</style>