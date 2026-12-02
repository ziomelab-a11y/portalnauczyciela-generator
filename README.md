const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET,POST,OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type,Authorization"
};

const reply = (data, status = 200) =>
  new Response(JSON.stringify(data), {
    status,
    headers: { "Content-Type": "application/json; charset=utf-8", ...CORS }
  });

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (request.method === "OPTIONS") return new Response(null, { headers: CORS });
    if (url.pathname === "/api/health" || url.pathname === "/") {
      return reply({ ok: true, app: "EduGenerator (Google Gemini)" });
    }
    if (url.pathname === "/api/generate" && request.method === "POST") {
      return generate(request, env);
    }
    if (url.pathname === "/api/image" && request.method === "POST") {
      return reply(
        { error: "Generowanie obrazków wymaga płatnego klucza OpenAI (darmowe Google AI Studio obsługuje tylko tekst, PDF i analizę zdjęć)." },
        400
      );
    }
    if (env.ASSETS) return env.ASSETS.fetch(request);
    return reply({ error: "Nie znaleziono strony." }, 404);
  }
};

async function generate(request, env) {
  if (!env.GEMINI_API_KEY) {
    return reply({ error: "Brak sekretu GEMINI_API_KEY w Cloudflare." }, 500);
  }

  try {
    const f = await request.formData();
    const get = (k) => String(f.get(k) || "");

    const promptText = `Przygotuj po polsku materiał edukacyjny.
Rodzaj: ${get("materialType")}
Przedmiot: ${get("subject") || "nie podano"}
Klasa: ${get("grade") || "nie podano"}
Poziom: ${get("difficulty") || "średni"}
Liczba zadań/długość: ${get("count") || "10"}
Dodatkowe wymagania: ${get("instructions")}

Zasady: wykorzystaj przesłane źródła jako podstawę. Nie dopisuj niepotwierdzonych faktów. Jeśli źródło jest nieczytelne lub niewystarczające, wyraźnie to zaznacz. Przy sprawdzianie/kartkówce dodaj jasne polecenia, numerację i osobny klucz odpowiedzi na końcu. Klucz nie może znaleźć się w części dla ucznia.`;

    const parts = [{ text: promptText }];

    const files = f.getAll("files").filter((x) => x && typeof x.arrayBuffer === "function");
    for (const file of files) {
      const bytes = new Uint8Array(await file.arrayBuffer());
      const mime = file.type || "application/octet-stream";

      if (mime.startsWith("image/") || mime === "application/pdf" || file.name.toLowerCase().endsWith(".pdf")) {
        const cleanMime = mime === "application/octet-stream" ? "application/pdf" : mime;
        parts.push({
          inline_data: {
            mime_type: cleanMime,
            data: toB64(bytes)
          }
        });
      } else if (mime.startsWith("text/") || file.name.toLowerCase().endsWith(".txt")) {
        parts.push({
          text: `\n--- ${file.name} ---\n${new TextDecoder().decode(bytes)}`
        });
      } else {
        parts.push({
          text: `Plik ${file.name} ma format nieobsługiwany w tej wersji. Poproś o PDF, obraz lub TXT.`
        });
      }
    }

    const host = "generativelanguage" + ".googleapis.com";
    const apiKey = encodeURIComponent(env.GEMINI_API_KEY.trim());
    const modelsToTry = ["gemini-3.8-flash", "gemini-3.1-flash-lite-preview", "gemini-3.0-flash"];

    let lastError = "Serwery Google są chwilowo zajęte.";

    for (const modelName of modelsToTry) {
      const geminiUrl = "https://" + host + "/v1beta/models/" + modelName + ":generateContent?key=" + apiKey;

      const response = await fetch(geminiUrl, {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({
          contents: [{ role: "user", parts }]
        })
      });

      const rawText = await response.text();
      let data;
      try {
        data = JSON.parse(rawText);
      } catch {
        lastError = "Nieoczekiwana odpowiedź serwera.";
        continue;
      }

      if (!response.ok) {
        lastError = data.error?.message || "Błąd API Gemini.";
        if (response.status === 503 || response.status === 429 || response.status === 404) continue;
        return reply({ error: "Google AI: " + lastError }, response.status);
      }

      const text =
        data?.candidates?.[0]?.content?.parts
          ?.map((p) => p.text || "")
          .join("\n") || "";

      return reply({ text: text || "Model nie zwrócił tekstu." });
    }

    return reply({ error: "Google AI (" + lastError + ")" }, 503);
  } catch (e) {
    return reply({ error: e.message || "Błąd serwera." }, 500);
  }
}

function toB64(bytes) {
  let bin = "";
  for (let i = 0; i < bytes.length; i += 0x8000) {
    bin += String.fromCharCode(...bytes.subarray(i, i + 0x8000));
  }
  return btoa(bin);
}
