# Batch-sti
batch sticker scanner 

<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Batch Scanner & QR Generator</title>

<script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
* {box-sizing:border-box}
body {
  margin:0;
  padding:15px;
  background:#eef2f7;
  font-family:Arial,sans-serif;
  color:#172033;
}
.container {
  max-width:850px;
  margin:auto;
  background:white;
  padding:20px;
  border-radius:15px;
  box-shadow:0 3px 15px #0001;
}
h1 {text-align:center;color:#0759a5;font-size:25px}
.subtitle {text-align:center;color:#666}
.section {
  border:1px solid #ddd;
  padding:15px;
  border-radius:10px;
  margin-top:16px;
}
h3 {margin-top:0;color:#0759a5}
input,select,textarea {
  width:100%;
  padding:12px;
  margin-top:8px;
  border:1px solid #ccc;
  border-radius:7px;
  font-size:15px;
}
button {
  padding:12px 16px;
  border:0;
  border-radius:7px;
  background:#0875d1;
  color:white;
  font-size:15px;
  font-weight:bold;
  cursor:pointer;
  margin:5px 2px;
}
button:disabled {opacity:.5;cursor:not-allowed}
.green {background:#138b48}
.red {background:#d63838}
.gray {background:#555}
#status {
  padding:12px;
  background:#edf5ff;
  border-radius:7px;
  margin-top:12px;
  line-height:1.6;
  white-space:pre-wrap;
}
.progress {
  width:100%;
  height:10px;
  background:#ddd;
  border-radius:10px;
  overflow:hidden;
  margin-top:10px;
}
#progressBar {
  height:100%;
  width:0%;
  background:#138b48;
  transition:.2s;
}
#cameraVideo {
  width:100%;
  max-height:350px;
  background:#111;
  border-radius:10px;
  display:none;
}
#cameraCanvas {display:none}
#output {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:15px;
  margin-top:15px;
}
.qr-card {
  border:1px solid #ddd;
  border-radius:10px;
  padding:12px;
  text-align:center;
  overflow-wrap:anywhere;
}
.qr-card canvas,.qr-card img {
  max-width:100%;
  height:auto;
  margin:auto;
}
.qr-title {font-weight:bold;margin-bottom:8px}
.small {font-size:12px;color:#666}
label {display:block;margin:10px 0}
.hidden {display:none}
</style>
</head>

<body>
<div class="container">

<h1>Batch Scanner & QR Generator</h1>
<p class="subtitle">Automatic Batch Number Detection & QR Code Maker</p>

<div class="section">
<h3>1. Upload Documents / Photos</h3>

<input type="file" id="fileInput"
accept="image/*,.pdf"
multiple>

<p class="small">
एक साथ कई फोटो या PDF अपलोड कर सकते हैं।
</p>

<button onclick="startScan()" id="scanBtn">
Scan & Extract Batch Number
</button>
</div>

<div class="section">
<h3>2. Camera Scanner</h3>

<button onclick="startCamera()" class="green">
Open Camera
</button>

<video id="cameraVideo" autoplay playsinline></video>
<canvas id="cameraCanvas"></canvas>

<div id="cameraControls" class="hidden">
<button onclick="capturePhoto()">Capture Photo</button>
<button onclick="stopCamera()" class="red">Close Camera</button>
</div>
</div>

<div class="section">
<h3>3. Processing Status</h3>
<div id="status">कृपया फोटो या PDF अपलोड करें।</div>
<div class="progress">
<div id="progressBar"></div>
</div>
</div>

<div class="section">
<h3>4. Extracted Batch Numbers</h3>

<p class="small">
यहाँ नंबरों को जाँचें। यदि कोई गलती हो तो उसे सुधार सकते हैं।
हर लाइन में एक Batch Number रखें।
</p>

<textarea id="batchNumbers" rows="9"
placeholder="यहाँ Batch Numbers दिखाई देंगे..."></textarea>

<button onclick="generateQR()" class="green">
Generate QR Codes
</button>

<button onclick="clearAll()" class="red">
Clear All
</button>
</div>

<div class="section">
<h3>5. QR Code Settings</h3>

<label>QR Generation Method</label>
<select id="qrMode">
<option value="both">Both - Separate + Combined</option>
<option value="separate">Separate QR Codes</option>
<option value="combined">Combined QR Code</option>
</select>

<label>Combined QR Separator</label>
<select id="separator">
<option value="newline">New Line</option>
<option value="slash">/ (Slash)</option>
<option value="comma">Comma (,)</option>
</select>

<label>QR Code Size</label>
<select id="qrSize">
<option value="200">200 x 200</option>
<option value="300" selected>300 x 300</option>
<option value="400">400 x 400</option>
<option value="500">500 x 500</option>
</select>
</div>

<div class="section">
<h3>6. Generated QR Codes</h3>
<div id="output"></div>

<button onclick="downloadPNGs()" class="green">
Download PNG
</button>

<button onclick="downloadPDF()" class="gray">
Download PDF
</button>
</div>

</div>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc =
'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

let cameraStream = null;
let qrImages = [];
let isProcessing = false;

const statusBox = document.getElementById('status');

function setStatus(message) {
  statusBox.textContent = message;
}

function setProgress(value) {
  document.getElementById('progressBar').style.width =
  Math.max(0, Math.min(100,value)) + '%';
}

function sleep(ms) {
  return new Promise(resolve => setTimeout(resolve,ms));
}

// ---------- FILE AND IMAGE PROCESSING ----------

async function startScan() {
  if(isProcessing) return;

  const files = Array.from(
    document.getElementById('fileInput').files
  );

  if(!files.length) {
    alert('कृपया फोटो या PDF अपलोड करें।');
    return;
  }

  isProcessing = true;
  document.getElementById('scanBtn').disabled = true;

  let allNumbers = [];

  try {
    setStatus('OCR इंजन शुरू हो रहा है...');

    const worker = await Tesseract.createWorker('eng');

    let total = 0;
    let done = 0;

    for(const file of files) {
      if(file.type === 'application/pdf' ||
         file.name.toLowerCase().endsWith('.pdf')) {
        const pdf = await pdfjsLib.getDocument({
          data: await file.arrayBuffer()
        }).promise;
        total += pdf.numPages;
      } else if(file.type.startsWith('image/')) {
        total++;
      }
    }

    if(total === 0) throw new Error('कोई मान्य फोटो या PDF नहीं मिली।');

    for(const file of files) {
      let pages = [];

      if(file.type === 'application/pdf' ||
         file.name.toLowerCase().endsWith('.pdf')) {

        const pdf = await pdfjsLib.getDocument({
          data: await file.arrayBuffer()
        }).promise;

        for(let p=1; p<=pdf.numPages; p++) {
          const page = await pdf.getPage(p);
          const viewport = page.getViewport({scale:2});

          const canvas = document.createElement('canvas');
          canvas.width = viewport.width;
          canvas.height = viewport.height;

          await page.render({
            canvasContext:canvas.getContext('2d'),
            viewport:viewport
          }).promise;

          pages.push(canvas);
        }

      } else if(file.type.startsWith('image/')) {
        const img = await loadImage(file);
        const canvas = document.createElement('canvas');

        const scale = Math.min(2,2000/Math.max(img.width,img.height));
        canvas.width = img.width*scale;
        canvas.height = img.height*scale;

        canvas.getContext('2d').drawImage(
          img,0,0,canvas.width,canvas.height
        );

        pages.push(canvas);
      }

      for(const canvas of pages) {
        done++;

        setStatus(
          'फाइल: '+file.name+
          '\nपेज: '+done+' / '+total+
          '\nBatch Number खोजे जा रहे हैं...'
        );

        const result = await worker.recognize(canvas);

        const numbers = extractBatchNumbers(result.data,canvas.width);

        allNumbers.push(...numbers);

        setProgress(done/total*100);
      }
    }

    await worker.terminate();

    allNumbers = [...new Set(allNumbers)];

    document.getElementById('batchNumbers').value =
      allNumbers.join('\n');

    setStatus(
      'स्कैन पूरा हुआ।\n'+
      'कुल Batch Numbers: '+allNumbers.length+
      '\nकृपया QR बनाने से पहले नंबरों की जाँच करें।'
    );

  } catch(error) {
    console.error(error);
    setStatus('Error: '+error.message+
      '\nकृपया फोटो/PDF जाँचकर दोबारा कोशिश करें।');
  } finally {
    isProcessing = false;
    document.getElementById('scanBtn').disabled = false;
  }
}

function loadImage(file) {
  return new Promise((resolve,reject)=>{
    const img = new Image();
    const url = URL.createObjectURL(file);

    img.onload = ()=>{
      URL.revokeObjectURL(url);
      resolve(img);
    };

    img.onerror = ()=>{
      URL.revokeObjectURL(url);
      reject(new Error('फोटो खुल नहीं पाई।'));
    };

    img.src = url;
  });
}

// ---------- BATCH NUMBER DETECTION ----------

function extractBatchNumbers(data,imageWidth) {

  const words = (data.words || [])
    .filter(w => w.text && w.text.trim());

  if(!words.length) return [];

  // OCR words को उनके Y position के अनुसार rows में रखना
  const sorted = [...words].sort(
    (a,b)=>(a.bbox.y0+a.bbox.y1)-(b.bbox.y0+b.bbox.y1)
  );

  const rows = [];

  for(const word of sorted) {
    const cy = (word.bbox.y0+word.bbox.y1)/2;

    let row = rows.find(r=>Math.abs(r.y-cy)<15);

    if(!row) {
      row={y:cy,words:[]};
      rows.push(row);
    }

    row.words.push(word);
  }

  rows.sort((a,b)=>a.y-b.y);

  for(const row of rows) {
    row.words.sort((a,b)=>a.bbox.x0-b.bbox.x0);
  }

  // BATCH या LOT header खोजें
  let header = null;

  for(const row of rows) {
    for(const word of row.words) {
      const t=word.text.toUpperCase().replace(/[^A-Z]/g,'');

      if(['BATCH','BATCHNO','BATCHNUMBER','LOT','LOTNO'].includes(t)) {
        header={
          y:row.y,
          x:(word.bbox.x0+word.bbox.x1)/2
        };
        break;
      }
    }
    if(header) break;
  }

  const output=[];

  if(header) {
    // Batch header के नीचे उसी column के नंबर लेना
    for(const row of rows) {
      if(row.y<=header.y) continue;

      const candidates = row.words.filter(w=>{
        const x=(w.bbox.x0+w.bbox.x1)/2;
        return Math.abs(x-header.x)<Math.max(90,imageWidth*.12);
      });

      for(const w of candidates) {
        const value=cleanBatch(w.text);
        if(isBatchCandidate(value)) output.push(value);
      }
    }
  }

  // Header नहीं मिला तो सामान्य alphanumeric उम्मीदवार
  if(output.length===0) {
    for(const row of rows) {
      const line=row.words.map(w=>w.text).join(' ');
      const tokens=line.match(/[A-Za-z0-9][A-Za-z0-9\-]{5,24}/g)||[];

      for(const token of tokens) {
        const value=cleanBatch(token);
        if(isBatchCandidate(value)) output.push(value);
      }
    }
  }

  return output;
}

function cleanBatch(value) {
  return value.trim().replace(/^[^A-Za-z0-9]+|[^A-Za-z0-9]+$/g,'');
}

function isBatchCandidate(value) {
  if(!/^[A-Za-z0-9][A-Za-z0-9-]{5,24}$/.test(value)) return false;

  // केवल अंक वाले छोटे नंबर और सामान्य शब्द हटाना
  if(/^\d+$/.test(value) && value.length<8) return false;

  const common=[
    'BATCHNUMBER','BATCHNO','PRODUCT','NUMBER',
    'SERIALNUMBER','QUANTITY','MATERIAL'
  ];

  if(common.includes(value.toUpperCase())) return false;

  return true;
}

// ---------- CAMERA ----------

async function startCamera() {
  try {
    cameraStream = await navigator.mediaDevices.getUserMedia({
      video:{facingMode:{ideal:'environment'}},
      audio:false
    });

    const video=document.getElementById('cameraVideo');
    video.srcObject=cameraStream;
    video.style.display='block';

    document.getElementById('cameraControls').classList.remove('hidden');

  } catch(error) {
    alert('कैमरा चालू नहीं हो पाया। HTTPS वेबसाइट पर अनुमति दें।');
  }
}

function capturePhoto() {
  const video=document.getElementById('cameraVideo');
  const canvas=document.getElementById('cameraCanvas');

  canvas.width=video.videoWidth;
  canvas.height=video.videoHeight;

  canvas.getContext('2d').drawImage(video,0,0);

  canvas.toBlob(blob=>{
    const file=new File([blob],'camera-scan.jpg',{
      type:'image/jpeg'
    });

    const input=document.getElementById('fileInput');

    const dt=new DataTransfer();

    for(const f of input.files) dt.items.add(f);
    dt.items.add(file);

    input.files=dt.files;

    stopCamera();
    setStatus('कैमरा फोटो अपलोड हो गई। अब Scan & Extract Batch Number दबाएँ।');
  },'image/jpeg',.95);
}

function stopCamera() {
  if(cameraStream) {
    cameraStream.getTracks().forEach(track=>track.stop());
    cameraStream=null;
  }

  document.getElementById('cameraVideo').style.display='none';
  document.getElementById('cameraControls').classList.add('hidden');
}

// ---------- QR GENERATION ----------

function generateQR() {

  const numbers=document.getElementById('batchNumbers')
    .value.split(/\n/)
    .map(x=>x.trim())
    .filter(Boolean);

  if(!numbers.length) {
    alert('पहले Batch Numbers निकालें या लिखें।');
    return;
  }

  const mode=document.getElementById('qrMode').value;
  const size=parseInt(document.getElementById('qrSize').value);
  const separator=document.getElementById('separator').value;

  let sep='\n';
  if(separator==='slash') sep='/';
  if(separator==='comma') sep=',';

  const output=document.getElementById('output');
  output.innerHTML='';
  qrImages=[];

  const jobs=[];

  if(mode==='separate' || mode==='both') {
    numbers.forEach((number,index)=>{
      jobs.push({
        title:'Batch '+(index+1)+': '+number,
        value:number
      });
    });
  }

  if(mode==='combined' || mode==='both') {
    jobs.push({
      title:'Combined QR Code',
      value:numbers.join(sep)
    });
  }

  jobs.forEach((job,index)=>{
    const card=document.createElement('div');
    card.className='qr-card';

    const title=document.createElement('div');
    title.className='qr-title';
    title.textContent=job.title;

    const qr=document.createElement('div');
    qr.id='qr_'+index;

    const text=document.createElement('div');
    text.className='small';
    text.textContent=job.value.length>100
      ?job.value.slice(0,100)+'...'
      :job.value;

    card.appendChild(title);
    card.appendChild(qr);
    card.appendChild(text);

    output.appendChild(card);

    new QRCode(qr,{
      text:job.value,
      width:size,
      height:size,
      correctLevel:QRCode.CorrectLevel.M
    });

    qrImages.push({
      title:job.title,
      value:job.value,
      element:qr
    });
  });

  setStatus('QR Code तैयार हो गए। कुल QR Codes: '+jobs.length);
}

// ---------- DOWNLOAD PNG ----------

async function getQRCanvas(item) {
  await sleep(150);

  const canvas=item.element.querySelector('canvas');

  if(canvas) return canvas;

  const img=item.element.querySelector('img');

  if(img) {
    if(!img.complete) {
      await new Promise(resolve=>{
        img.onload=resolve;
        img.onerror=resolve;
      });
    }

    const c=document.createElement('canvas');
    c.width=img.naturalWidth;
    c.height=img.naturalHeight;
    c.getContext('2d').drawImage(img,0,0);
    return c;
  }

  throw new Error('QR Image उपलब्ध नहीं है।');
}

async function downloadPNGs() {
  if(!qrImages.length) {
    alert('पहले QR Generate करें।');
    return;
  }

  for(let i=0;i<qrImages.length;i++) {
    try {
      const canvas=await getQRCanvas(qrImages[i]);
      const link=document.createElement('a');

      link.href=canvas.toDataURL('image/png');
      link.download='Batch_QR_'+(i+1)+'.png';
      link.click();

      await sleep(250);
    } catch(error) {
      console.error(error);
    }
  }
}

// ---------- DOWNLOAD PDF ----------

async function downloadPDF() {
  if(!qrImages.length) {
    alert('पहले QR Generate करें।');
    return;
  }

  try {
    const {jsPDF}=window.jspdf;

    const pdf=new jsPDF({
      orientation:'portrait',
      unit:'mm',
      format:'a4'
    });

    for(let i=0;i<qrImages.length;i++) {
      if(i>0) pdf.addPage();

      const canvas=await getQRCanvas(qrImages[i]);
      const img=canvas.toDataURL('image/png');

      pdf.setFontSize(16);
      pdf.text('Batch QR Generator',105,20,{align:'center'});

      pdf.setFontSize(12);
      pdf.text(qrImages[i].title,105,35,{align:'center'});

      pdf.addImage(img,'PNG',55,48,100,100);

      pdf.setFontSize(9);
      const lines=pdf.splitTextToSize(qrImages[i].value,170);
      pdf.text(lines,20,165);
    }

    pdf.save('Batch_QR_Codes.pdf');

  } catch(error) {
    alert('PDF बनाने में समस्या: '+error.message);
  }
}

// ---------- CLEAR ----------

function clearAll() {
  if(!confirm('क्या आप सभी Batch Numbers और QR Codes हटाना चाहते हैं?')) return;

  document.getElementById('fileInput').value='';
  document.getElementById('batchNumbers').value='';
  document.getElementById('output').innerHTML='';

  qrImages=[];
  setProgress(0);
  setStatus('सभी डेटा साफ कर दिया गया है।');
}
</script>

</body>
</html>
