from flask import Flask, request, jsonify, send_file, render_template_string
from flask_cors import CORS
import cv2
import os
import yt_dlp
import numpy as np

app = Flask(__name__)
CORS(app)

UPLOAD = "uploads"
OUTPUT = "outputs"

os.makedirs(UPLOAD, exist_ok=True)
os.makedirs(OUTPUT, exist_ok=True)


HTML = """
<!DOCTYPE html>
<html>
<head>
<title>CleanCut</title>
<script src="https://cdn.tailwindcss.com"></script>
</head>

<body class="bg-black text-white flex items-center justify-center h-screen">

<div class="bg-gray-900 p-6 rounded-xl w-[400px]">

<h1 class="text-2xl mb-4 text-center">✂️ CleanCut</h1>

<input type="file" id="file" class="mb-3 text-black w-full"/>

<input id="link" placeholder="video link"
class="w-full p-2 text-black mb-3"/>

<button onclick="uploadFile()"
class="w-full bg-white text-black py-2 mb-2">Upload</button>

<button onclick="uploadLink()"
class="w-full border py-2">Link</button>

<p id="status" class="mt-3 text-center text-sm"></p>

</div>

<script>
const API = "";

async function uploadFile(){
const f = document.getElementById("file").files[0];
if(!f) return alert("select file");

let fd = new FormData();
fd.append("video", f);

document.getElementById("status").innerText="processing...";

let res = await fetch("/upload",{method:"POST",body:fd});
let blob = await res.blob();
download(blob);

document.getElementById("status").innerText="done";
}

async function uploadLink(){
let url = document.getElementById("link").value;
if(!url) return alert("enter link");

document.getElementById("status").innerText="processing...";

let res = await fetch("/link",{
method:"POST",
headers:{"Content-Type":"application/json"},
body:JSON.stringify({url})
});

let blob = await res.blob();
download(blob);

document.getElementById("status").innerText="done";
}

function download(blob){
let a=document.createElement("a");
a.href=URL.createObjectURL(blob);
a.download="clean.mp4";
a.click();
}
</script>

</body>
</html>
"""


def clean(frame):
    gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    _, th = cv2.threshold(gray, 210, 255, cv2.THRESH_BINARY)
    mask = cv2.dilate(th, np.ones((5,5),np.uint8),2)
    return cv2.inpaint(frame, mask, 3, cv2.INPAINT_TELEA)


def process(inp, outp):
    cap = cv2.VideoCapture(inp)
    fps = cap.get(cv2.CAP_PROP_FPS) or 30
    w = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))
    h = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT))

    out = cv2.VideoWriter(outp, cv2.VideoWriter_fourcc(*"mp4v"), fps, (w,h))

    while True:
        r, f = cap.read()
        if not r:
            break
        out.write(clean(f))

    cap.release()
    out.release()


@app.route("/")
def home():
    return render_template_string(HTML)


@app.route("/upload", methods=["POST"])
def upload():
    f = request.files["video"]
    inp = os.path.join(UPLOAD, f.filename)
    outp = os.path.join(OUTPUT, "out.mp4")

    f.save(inp)
    process(inp, outp)

    return send_file(outp, as_attachment=True)


@app.route("/link", methods=["POST"])
def link():
    url = request.json["url"]

    inp = os.path.join(UPLOAD, "video.mp4")
    outp = os.path.join(OUTPUT, "out.mp4")

    yt_dlp.YoutubeDL({"outtmpl": inp, "format": "mp4"}).download([url])

    process(inp, outp)

    return send_file(outp, as_attachment=True)


if __name__ == "__main__":
    app.run(debug=True)
