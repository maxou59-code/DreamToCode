DreamToCodedreamtocode/
├─ app/
│  ├─ main.py
│  ├─ generator.py
│  ├─ templates/
│  │  ├─ readme.tpl.md
│  │  └─ index_html.tpl
│  └─ utils.py
├─ cli.py
└─ requirements.txt
# app/main.py
from fastapi import FastAPI, Form, UploadFile, File
from fastapi.responses import JSONResponse
from .generator import generate_project_from_text
from pydantic import BaseModel

app = Fastapi = FastAPI(title="DreamToCode")

class RequestPayload(BaseModel):
    dream_text: str
    mode: str = "normal"  # normal | hallucinate

@app.post("/generate")
async def generate(payload: RequestPayload):
    result = generate_project_from_text(payload.dream_text, mode=payload.mode)
    return JSONResponse(result)
# app/generator.py
import os
import uuid
from jinja2 import Environment, FileSystemLoader
from .utils import slugify, simple_prompt_to_api_stub

TEMPLATE_DIR = os.path.join(os.path.dirname(__file__), "templates")
env = Environment(loader=FileSystemLoader(TEMPLATE_DIR))

def generate_project_from_text(text: str, mode: str = "normal"):
    """
    Crée un mini-repo en mémoire (dossier + fichiers) et renvoie le chemin.
    """
    repo_id = slugify(text)[:40] + "-" + uuid.uuid4().hex[:6]
    out_dir = os.path.abspath(os.path.join("generated", repo_id))
    os.makedirs(out_dir, exist_ok=True)

    # 1) README
    readme_t = env.get_template("readme.tpl.md")
    readme_content = readme_t.render(title=text[:60], description=text, mode=mode)
    with open(os.path.join(out_dir, "README.md"), "w", encoding="utf-8") as f:
        f.write(readme_content)

    # 2) small html prototype
    html_t = env.get_template("index_html.tpl")
    html = html_t.render(title=text[:60], snippet=simple_prompt_to_api_stub(text))
    with open(os.path.join(out_dir, "index.html"), "w", encoding="utf-8") as f:
        f.write(html)

    # 3) a tiny API stub (node or python)
    api_py = f'''# auto-generated API stub
from fastapi import FastAPI
app = FastAPI()

@app.get("/hello")
def hello():
    return {{"message": "This is a generated API for: {text[:50].replace('"','\\\"')}"}}
'''
    with open(os.path.join(out_dir, "api_stub.py"), "w", encoding="utf-8") as f:
        f.write(api_py)

    # 4) meta (manifest)
    manifest = {
        "id": repo_id,
        "title": text[:80],
        "files": ["README.md", "index.html", "api_stub.py"]
    }

    return {"status": "ok", "repo_id": repo_id, "out_dir": out_dir, "manifest": manifest}
# app/utils.py
import re

def slugify(s: str) -> str:
    s = s.lower()
    s = re.sub(r"[^a-z0-9]+", "-", s)
    s = re.sub(r"-+", "-", s).strip("-")
    return s[:80]

def simple_prompt_to_api_stub(text: str) -> str:
    # Placeholder: ici tu brancherais l'API LLM. On retourne un petit snippet
    return f"// Prototype UI pour: {text[:80].replace('\\n',' ')}"
# {{ title }}

Généré automatiquement par **DreamToCode**.

## Description
{{ description }}

## Mode
{{ mode }}

## Contenu
- index.html — prototype UI
- api_stub.py — stub d'API
<!doctype html>
<html>
<head>
  <meta charset="utf-8">
  <title>{{ title }}</title>
  <style>body{font-family:Arial;padding:24px}</style>
</head>
<body>
  <h1>{{ title }}</h1>
  <p>{{ snippet }}</p>
  <button id="try">Run demo</button>
  <script>
    document.getElementById('try').addEventListener('click', ()=> {
      alert("Demo: {{ title }}");
    });
  </script>
</body>
</html>
# cli.py
import argparse
from app.generator import generate_project_from_text

def main():
    p = argparse.ArgumentParser()
    p.add_argument("text", help="Description / rêve")
    p.add_argument("--mode", default="normal", choices=["normal","hallucinate"])
    args = p.parse_args()
    res = generate_project_from_text(args.text, mode=args.mode)
    print("Généré:", res["out_dir"])

if __name__ == "__main__":
    main()
