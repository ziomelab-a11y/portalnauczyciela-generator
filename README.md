const CORS = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Methods": "GET,POST,OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type,Authorization"
};
const reply = (data, status=200) => new Response(JSON.stringify(data), {
  status, headers: {"Content-Type":"application/json; charset=utf-8", ...CORS}
});
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (request.method === "OPTIONS") return new Response(null,{headers:CORS});
    if (url.pathname === "/api/health") return reply({ok:true,app:"EduGenerator"});
    if (url.pathname === "/api/generate" && request.method === "POST") return generate(request,env);
    if (url.pathname === "/api/image" && request.method === "POST") return image(request,env);
    return env.ASSETS.fetch(request);
  }
};
async function generate(request,env) {
  if (!env.OPENAI_API_KEY) return reply({error:"Brak sekretu OPENAI_API_KEY w Cloudflare."},500);
  try {
    const f=await request.formData();
    const get=k=>String(f.get(k)||"");
    const content=[{type:"input_text",text:
`Przygotuj po polsku materiał edukacyjny.
Rodzaj: ${get("materialType")}
Przedmiot: ${get("subject")||"nie podano"}
Klasa: ${get("grade")||"nie podano"}
Poziom: ${get("difficulty")||"średni"}
Liczba zadań/długość: ${get("count")||"10"}
Dodatkowe wymagania: ${get("instructions")}

Zasady: wykorzystaj przesłane źródła jako podstawę. Nie dopisuj niepotwierdzonych faktów. Jeśli źródło jest nieczytelne lub niewystarczające, wyraźnie to zaznacz. Przy sprawdzianie/kartkówce dodaj jasne polecenia, numerację i osobny klucz odpowiedzi na końcu. Klucz nie może znaleźć się w części dla ucznia.`}];
    const files=f.getAll("files").filter(x=>x && typeof x.arrayBuffer==="function");
    for (const file of files) {
      const bytes=new Uint8Array(await file.arrayBuffer());
      const mime=file.type||"application/octet-stream";
      if (mime.startsWith("image/")) {
        content.push({type:"input_image",image_url:`data:${mime};base64,${toB64(bytes)}`});
      } else if (mime==="application/pdf" || file.name.toLowerCase().endsWith(".pdf")) {
        content.push({type:"input_file",filename:file.name,file_data:`data:application/pdf;base64,${toB64(bytes)}`});
      } else if (mime.startsWith("text/") || file.name.toLowerCase().endsWith(".txt")) {
        content.push({type:"input_text",text:`\n--- ${file.name} ---\n${new TextDecoder().decode(bytes)}`});
      } else {
        content.push({type:"input_text",text:`Plik ${file.name} ma format nieobsługiwany w tej wersji. Poproś o PDF, obraz lub TXT.`});
      }
    }
    const response=await fetch("https://api.openai.com/v1/responses",{
      method:"POST",headers:{"Authorization":`Bearer ${env.OPENAI_API_KEY}`,"Content-Type":"application/json"},
      body:JSON.stringify({model:env.OPENAI_TEXT_MODEL||"gpt-4.1",input:[{role:"user",content}]})
    });
    const data=await response.json();
    if(!response.ok)return reply({error:data.error?.message||"Błąd API AI."},response.status);
    const text=(data.output||[]).flatMap(x=>x.content||[]).filter(x=>x.type==="output_text").map(x=>x.text).join("\n");
    return reply({text:text||"Model nie zwrócił tekstu."});
  } catch(e) { return reply({error:e.message||"Błąd serwera."},500); }
}
async function image(request,env) {
  if (!env.OPENAI_API_KEY) return reply({error:"Brak sekretu OPENAI_API_KEY w Cloudflare."},500);
  try {
    const {prompt,style="Ilustracja edukacyjna",size="1024x1024"}=await request.json();
    if(!prompt?.trim())return reply({error:"Wpisz opis grafiki."},400);
    const response=await fetch("https://api.openai.com/v1/images/generations",{
      method:"POST",headers:{"Authorization":`Bearer ${env.OPENAI_API_KEY}`,"Content-Type":"application/json"},
      body:JSON.stringify({model:env.OPENAI_IMAGE_MODEL||"gpt-image-2.5-sunburst",
        prompt:`Stwórz wysokiej jakości ilustrację do polskiego materiału edukacyjnego. Styl: ${style}. ${prompt}. Kompozycja czytelna, merytorycznie wiarygodna, bez znaków wodnych i przypadkowych napisów.`,
        size, n:1, output_format:"png"})
    });
    const data=await response.json();
    if(!response.ok)return reply({error:data.error?.message||"Błąd generowania obrazu."},response.status);
    const b64=data.data?.[0]?.b64_json;
    if(!b64)return reply({error:"API nie zwróciło obrazu."},502);
    return reply({dataUrl:`data:image/png;base64,${b64}`});
  } catch(e) { return reply({error:e.message||"Błąd generowania obrazu."},500); }
}
function toB64(bytes){let bin="";for(let i=0;i<bytes.length;i+=0x8000)bin+=String.fromCharCode(...bytes.subarray(i,i+0x8000));return btoa(bin);}
