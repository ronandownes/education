---
layout: doc
title: Dyslexia
permalink: /sen/dyslexia.html
eyebrow: INCLUSION AND DIFFERENTIATION
intro: Remove literacy barriers without reducing mathematical challenge.
---
[Inclusion and Differentiation]({{ '/domains/inclusion.html' | relative_url }}) · [SEN and AEN notes]({{ '/sen-inclusion.html' | relative_url }})

## Quick recall

**Access text · Build language · Show learning · Review**

<div id="dyslexia-practice">
  <div class="dys-controls" role="group" aria-label="Recall mode">
    <button type="button" data-mode="full" aria-pressed="true">Full</button>
    <button type="button" data-mode="headings" aria-pressed="false">Headings</button>
    <button type="button" data-mode="blank" aria-pressed="false">Blank</button>
    <button type="button" id="dys-read">Read aloud</button>
  </div>
  <p id="dys-answer"><strong>Spoken answer:</strong> I approach dyslexia through three areas: accessing text, building mathematical language and demonstrating learning. I use clear layouts, short instructions and minimise unnecessary copying. I explicitly teach vocabulary and notation, supported by visual representations and worked examples. I allow appropriate processing time, use familiar assistive technology where helpful and provide appropriate ways for students to demonstrate their mathematical understanding. I review the effectiveness of the support and maintain high mathematical expectations.</p>
  <table class="dys-table">
    <thead><tr><th>Access text</th><th>Build language</th><th>Show learning</th><th>Review</th></tr></thead>
    <tbody><tr><td>Clear layout<br>Chunk instructions<br>Minimise copying<br>Oral support</td><td>Pre-teach vocabulary<br>Explain notation<br>Visual representations<br>Worked examples</td><td>Processing time<br>Assistive technology<br>Oral explanation<br>Accessible assessment</td><td>Participation<br>Understanding<br>Independence<br>Adjust support</td></tr></tbody>
  </table>
  <p id="dys-hint" aria-live="polite">Read, then reconstruct the answer using headings only.</p>
</div>

<style>
.dys-controls{display:flex;gap:.5rem;flex-wrap:wrap;margin:1rem 0}.dys-controls button{font:inherit;padding:.5rem .85rem;background:#fff;color:#23445e;border:1px solid #aebdc9;border-radius:6px;cursor:pointer}.dys-controls button[aria-pressed=true]{background:#23445e;color:white}.dys-table{width:100%;table-layout:fixed}.dys-table td{vertical-align:top;overflow-wrap:anywhere}.dys-table [data-concealed]{color:transparent;user-select:none}.dys-table [data-concealed]::selection{background:transparent}@media print{.dys-controls{display:none}}@media(max-width:600px){.dys-table{font-size:.75rem}}
</style>
<script>
(()=>{const root=document.getElementById('dyslexia-practice');if(!root)return;const answer=root.querySelector('#dys-answer'),hint=root.querySelector('#dys-hint');const cells=[...root.querySelectorAll('tbody td')],heads=[...root.querySelectorAll('thead th')];const original=[...cells,...heads].map(el=>[el,el.innerHTML]);const read=root.querySelector('#dys-read');function mode(m){root.querySelectorAll('[data-mode]').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset.mode===m)));answer.hidden=m!=='full';original.forEach(([el,html])=>{const hide=m==='blank'||(m==='headings'&&cells.includes(el));el.innerHTML=hide?'&nbsp;':html;});hint.textContent=m==='full'?'Read, then reconstruct the answer using headings only.':m==='headings'?'Speak from these headings without looking at the answer.':'Recall all four headings and explain each one aloud.';if('speechSynthesis' in window)window.speechSynthesis.cancel();read.disabled=m!=='full'||!('speechSynthesis' in window);}root.querySelectorAll('[data-mode]').forEach(b=>b.addEventListener('click',()=>mode(b.dataset.mode)));read.addEventListener('click',()=>{if(!('speechSynthesis' in window))return;window.speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(answer.textContent.replace('Spoken answer:',''));u.lang='en-IE';u.rate=.85;window.speechSynthesis.speak(u);});mode('full');})();
</script>

## Understand the barrier

Dyslexia can affect reading accuracy, fluency and spelling. In mathematics, some learners may find written problems, unfamiliar vocabulary or copying and sequencing more demanding. Do not infer low mathematical ability or dyscalculia from a diagnosis of dyslexia. Identify the individual barrier and agree supports with the learner and SEN team.

## Classroom practice

| Barrier | Response | Check |
| --- | --- | --- |
| Dense instructions | Short steps, accessible layout and oral clarification where appropriate | Can the learner identify what the question asks? |
| Mathematical language | Pre-teach vocabulary and explain symbols explicitly | Can the learner distinguish terms such as evaluate, solve and simplify? |
| Transcription or sequencing | Worked examples, one calculation per line, reduced copying and visible stages | Can the learner record and explain the process accurately? |
| Reading and recording | Familiar assistive technology and appropriate response options | Can the learner demonstrate the intended mathematics? |
| Processing demands | Time, chunking and gradual removal of prompts | Is independence increasing? |

## Practical mathematics examples

**Word problems:** Read or clarify the wording when reading is not the intended learning target. Identify given information, the unknown and relevant mathematical relationships. Keep the mathematical reasoning with the learner.

**Algebra:** Model one transformation per line, explicitly name the operation and provide an example before independent practice. Use oral questioning to distinguish a notation error from a conceptual misconception.

**Trigonometry:** Label the triangle, identify the given and unknown sides and select the ratio. Fade the support as the learner demonstrates independence.

## Interview questions

- Q46 — How do you support a student with dyslexia in Mathematics?
- Q05 — How have you made Mathematics more accessible to students?
- Q67 — How do you design a fair Mathematics assessment?
- Q69 — How do you support literacy in the Mathematics classroom?

**Follow-up:** How do you maintain mathematical challenge?

Use a genuine anonymised example if asked about previous experience. Do not invent results.

## Assessment and accommodations

Check agreed individual supports and current examination arrangements with the SEN team. Classroom accommodations are not automatically authorised for state examinations; confirm current RACE arrangements separately. Assess the intended mathematics, while continuing to develop mathematical language.

## Related themes

[Working memory and cognitive load]({{ '/differentiation-accessibility.html' | relative_url }}) · [Assessment and feedback]({{ '/assessment-reporting.html' | relative_url }}) · [Teaching and learning]({{ '/teaching-learning.html' | relative_url }})
