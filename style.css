// BA Checker : fonction Netlify qui vérifie UN pseudo sur UNE plateforme.
// Appel : GET /api/check?platform=minecraft&name=abc
// Réponse : { status: "available" | "taken" | "unknown" | "invalid", detail }
//
// Règle d'or : on ne répond "available" que si la plateforme dit clairement que
// le pseudo n'existe pas. Au moindre doute : "unknown".

const UA =
  "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124.0 Safari/537.36";

async function http(url, { method = "GET", json, headers = {} } = {}) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), 7000);
  try {
    const h = { "User-Agent": UA, "Accept-Language": "en-US,en;q=0.9", ...headers };
    let body;
    if (json !== undefined) {
      body = JSON.stringify(json);
      h["Content-Type"] = "application/json";
    }
    const r = await fetch(url, { method, headers: h, body, signal: ctrl.signal, redirect: "follow" });
    const text = (await r.text()).slice(0, 300000);
    return { status: r.status, text };
  } finally {
    clearTimeout(timer);
  }
}

const enc = encodeURIComponent;

function byStatus(s, taken = [200], free = [404]) {
  if (taken.includes(s)) return ["taken", ""];
  if (free.includes(s)) return ["available", ""];
  return ["unknown", `Réponse inattendue (HTTP ${s})`];
}

const PLATFORMS = {
  discord: {
    rx: /^[A-Za-z0-9_.]{2,32}$/,
    async fn(n) {
      const r = await http("https://discord.com/api/v9/unique-username/username-attempt-unauthed", {
        method: "POST",
        json: { username: n.toLowerCase() },
      });
      if (r.status === 200) {
        const taken = JSON.parse(r.text).taken;
        if (taken === true) return ["taken", ""];
        if (taken === false) return ["available", ""];
      }
      return ["unknown", `Discord a refusé ou limité la requête (HTTP ${r.status})`];
    },
  },
  minecraft: {
    rx: /^[A-Za-z0-9_]{3,16}$/,
    async fn(n) {
      const r = await http("https://api.minecraftservices.com/minecraft/profile/lookup/name/" + enc(n));
      return byStatus(r.status);
    },
  },
  roblox: {
    rx: /^[A-Za-z0-9_]{3,20}$/,
    async fn(n) {
      const r = await http(
        `https://auth.roblox.com/v1/usernames/validate?Username=${enc(n)}&Birthday=2000-01-01&Context=Signup`
      );
      if (r.status !== 200) return ["unknown", `HTTP ${r.status}`];
      const code = JSON.parse(r.text).code;
      if (code === 0) return ["available", ""];
      if (code === 1) return ["taken", ""];
      if (code === 2 || code === 3) return ["invalid", "Refusé par Roblox"];
      return ["unknown", `Code ${code}`];
    },
  },
  github: {
    rx: /^[A-Za-z0-9-]{1,39}$/,
    async fn(n) {
      const r = await http("https://api.github.com/users/" + enc(n), {
        headers: { Accept: "application/vnd.github+json" },
      });
      if (r.status === 403 || r.status === 429) return ["unknown", "Limite de requêtes GitHub atteinte"];
      return byStatus(r.status);
    },
  },
  twitch: {
    rx: /^[A-Za-z0-9_]{4,25}$/,
    async fn(n) {
      const r = await http(`https://passport.twitch.tv/usernames/${enc(n)}?users_service=true`);
      return byStatus(r.status, [200], [204]);
    },
  },
  reddit: {
    rx: /^[A-Za-z0-9_-]{3,20}$/,
    async fn(n) {
      const r = await http("https://www.reddit.com/api/username_available.json?user=" + enc(n));
      if (r.status === 200) {
        const t = r.text.trim().toLowerCase();
        if (t === "true") return ["available", ""];
        if (t === "false") return ["taken", ""];
      }
      return ["unknown", `Reddit n'a pas répondu clairement (HTTP ${r.status})`];
    },
  },
  steam: {
    rx: /^[A-Za-z0-9_-]{3,32}$/,
    async fn(n) {
      const r = await http("https://steamcommunity.com/id/" + enc(n));
      if (r.status === 200) {
        if (r.text.includes("The specified profile could not be found")) return ["available", ""];
        if (r.text.includes("actual_persona_name") || r.text.includes("profile_header")) return ["taken", ""];
      }
      return ["unknown", `Réponse Steam ambiguë (HTTP ${r.status})`];
    },
  },
  youtube: {
    rx: /^[A-Za-z0-9_.-]{3,30}$/,
    async fn(n) {
      const r = await http("https://www.youtube.com/@" + enc(n));
      return byStatus(r.status);
    },
  },
  tiktok: {
    rx: /^[A-Za-z0-9_.]{2,24}$/,
    async fn(n) {
      const r = await http("https://www.tiktok.com/@" + enc(n));
      if (r.status === 200) {
        if (r.text.includes('"statusCode":10221') || r.text.includes('"statusCode":10202')) return ["available", ""];
        if (r.text.includes('"uniqueId"')) return ["taken", ""];
      }
      return ["unknown", "TikTok bloque souvent les vérifications automatiques"];
    },
  },
  chesscom: {
    rx: /^[A-Za-z0-9_-]{3,25}$/,
    async fn(n) {
      const r = await http("https://api.chess.com/pub/player/" + enc(n.toLowerCase()));
      return byStatus(r.status);
    },
  },
  lichess: {
    rx: /^[A-Za-z0-9_-]{2,20}$/,
    async fn(n) {
      const r = await http("https://lichess.org/api/user/" + enc(n));
      return byStatus(r.status);
    },
  },
};

const json = (obj, status = 200) =>
  new Response(JSON.stringify(obj), {
    status,
    headers: { "content-type": "application/json; charset=utf-8", "cache-control": "no-store" },
  });

function env(name) {
  try {
    if (globalThis.Netlify && Netlify.env) return Netlify.env.get(name);
  } catch (_) {}
  return typeof process !== "undefined" ? process.env[name] : undefined;
}

export default async (req) => {
  // Code d'accès optionnel : si la variable ACCESS_CODE existe sur Netlify, il est exigé.
  const need = env("ACCESS_CODE");
  if (need && req.headers.get("x-access-code") !== need) {
    return json({ error: "Code d'accès requis ou incorrect." }, 401);
  }
  const url = new URL(req.url);
  const platform = url.searchParams.get("platform") || "";
  const name = url.searchParams.get("name") || "";
  const p = Object.prototype.hasOwnProperty.call(PLATFORMS, platform) ? PLATFORMS[platform] : null;
  if (!p) return json({ error: "Plateforme inconnue." }, 400);
  if (!/^[A-Za-z0-9_.\-]{2,32}$/.test(name)) return json({ error: "Pseudo invalide." }, 400);
  if (!p.rx.test(name)) return json({ status: "invalid", detail: "Format refusé par la plateforme" });
  try {
    const [status, detail] = await p.fn(name);
    return json({ status, detail });
  } catch (e) {
    return json({ status: "unknown", detail: "Plateforme injoignable" });
  }
};

export const config = { path: "/api/check" };
