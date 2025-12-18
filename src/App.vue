<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';
import { marked } from 'marked';
// @ts-ignore
import html2pdf from 'html2pdf.js';

interface SavedDoc {
  name: string;
  content: string;
  lastModified: number;
}

const docName = ref<string>('Untitled Document');
const markdownText = ref<string>('# Hello Markdown\n\nStart typing your markdown here...');
const showSettings = ref<boolean>(false);
const recentDocs = ref<SavedDoc[]>([]);

// Resize State
const editorWidth = ref<number>(50); // Percentage
const isResizing = ref<boolean>(false);

// Initialize
onMounted(() => {
  loadRecentDocsList();
});

const compiledMarkdown = computed(() => {
  return marked(markdownText.value);
});

// Resize Logic
const startResize = () => {
  isResizing.value = true;
  document.addEventListener('mousemove', doResize);
  document.addEventListener('mouseup', stopResize);
  document.body.style.userSelect = 'none'; 
  document.body.style.cursor = 'col-resize';
};

const doResize = (event: MouseEvent) => {
  if (!isResizing.value) return;
  const container = document.querySelector('.main-content') as HTMLElement;
  if (!container) return;
  
  const containerRect = container.getBoundingClientRect();
  const mouseX = event.clientX - containerRect.left;
  const newWidthPercent = (mouseX / containerRect.width) * 100;

  if (newWidthPercent > 20 && newWidthPercent < 80) {
    editorWidth.value = newWidthPercent;
  }
};

const stopResize = () => {
  isResizing.value = false;
  document.removeEventListener('mousemove', doResize);
  document.removeEventListener('mouseup', stopResize);
  document.body.style.userSelect = '';
  document.body.style.cursor = '';
};

const loadRecentDocsList = () => {
  const docsStr = localStorage.getItem('markdown_docs');
  if (docsStr) {
    try {
      const parsed = JSON.parse(docsStr) as SavedDoc[];
      recentDocs.value = parsed.sort((a: SavedDoc, b: SavedDoc) => b.lastModified - a.lastModified);
    } catch (e) {
      console.error('Failed to parse docs', e);
      recentDocs.value = [];
    }
  }
};

const saveDocument = () => {
  if (!docName.value.trim()) {
    alert('Please enter a document name.');
    return;
  }

  const newDoc: SavedDoc = {
    name: docName.value,
    content: markdownText.value,
    lastModified: Date.now()
  };

  let docs: SavedDoc[] = [...recentDocs.value];
  const existingIndex = docs.findIndex((d: SavedDoc) => d.name === newDoc.name);
  
  if (existingIndex >= 0) {
    docs[existingIndex] = newDoc;
  } else {
    docs.push(newDoc);
  }

  localStorage.setItem('markdown_docs', JSON.stringify(docs));
  recentDocs.value = docs;
};

const loadDocument = (doc: SavedDoc) => {
  docName.value = doc.name;
  markdownText.value = doc.content;
  showSettings.value = false;
};

const newDocument = () => {
  window.open(window.location.href, '_blank');
};

const downloadPdf = () => {
  const element = document.getElementById('preview-content');
  if (!element) return;
  const opt = {
    margin: 0, // Zero margins usually better for exact pixel designs, or keep small
    filename: `${docName.value || 'document'}.pdf`,
    image: { type: 'jpeg', quality: 0.98 },
    html2canvas: { scale: 2, useCORS: true },
    jsPDF: { unit: 'px', format: [1928, 1758], orientation: 'landscape' }
  };
  // @ts-ignore
  html2pdf().set(opt).from(element).save();
};

const toggleSettings = () => {
  showSettings.value = !showSettings.value;
  if(showSettings.value) {
    loadRecentDocsList();
  }
};
</script>

<template>
  <div class="app-container">
    <header class="top-nav">
      <div class="nav-left">
        <svg class="app-icon" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 3v4a1 1 0 0 0 1 1h4"></path><path d="M17 21H7a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h7l5 5v11a2 2 0 0 1-2 2z"></path><line x1="9" y1="9" x2="10" y2="9"></line><line x1="9" y1="13" x2="15" y2="13"></line><line x1="9" y1="17" x2="15" y2="17"></line></svg>
        <span class="app-label">Markdown to PDF</span>
      </div>

      <div class="nav-center">
        <input type="text" v-model="docName" placeholder="Untitled Document" class="doc-name-input" />
      </div>

      <div class="nav-right">
        <button @click="newDocument" title="New Document (New Tab)" class="icon-btn">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="12" y1="5" x2="12" y2="19"></line><line x1="5" y1="12" x2="19" y2="12"></line></svg>
        </button>
        <button @click="saveDocument" title="Save Document" class="icon-btn">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M19 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h11l5 5v11a2 2 0 0 1-2 2z"></path><polyline points="17 21 17 13 7 13 7 21"></polyline><polyline points="7 3 7 8 15 8"></polyline></svg>
        </button>
        <button @click="downloadPdf" title="Generate PDF" class="icon-btn">
          <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"></path><polyline points="14 2 14 8 20 8"></polyline><line x1="12" y1="18" x2="12" y2="12"></line><line x1="9" y1="15" x2="15" y2="15"></line></svg>
        </button>
        <button @click="toggleSettings" title="Settings / Recent Documents" class="icon-btn">
           <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="3"></circle><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1 0 2.83 2 2 0 0 1-2.83 0l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-2 2 2 2 0 0 1-2-2v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83 0 2 2 0 0 1 0-2.83l.06-.06a1.65 1.65 0 0 0 .33-1.82 1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1-2-2 2 2 0 0 1 2-2h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 0-2.83 2 2 0 0 1 2.83 0l.06.06a1.65 1.65 0 0 0 1.82.33H9a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 2-2 2 2 0 0 1 2 2v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 0 2 2 0 0 1 0 2.83l-.06.06a1.65 1.65 0 0 0-.33 1.82V9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 2 2 2 2 0 0 1-2 2h-.09a1.65 1.65 0 0 0-1.51 1z"></path></svg>
        </button>
      </div>
    </header>

    <div class="main-content">
      <div class="editor-pane" :style="{ width: editorWidth + '%' }">
        <textarea v-model="markdownText" placeholder="Type your markdown here..." spellcheck="false"></textarea>
      </div>
      
      <div class="resize-handle" @mousedown="startResize"></div>

      <div class="preview-pane">
        <div id="preview-content" v-html="compiledMarkdown"></div>
      </div>
    </div>

    <div v-if="showSettings" class="modal-overlay" @click.self="toggleSettings">
      <div class="modal">
        <div class="modal-header">
          <h2>Recent Documents</h2>
          <button @click="toggleSettings" class="close-btn">&times;</button>
        </div>
        <div class="modal-body">
          <ul v-if="recentDocs.length" class="doc-list">
            <li v-for="doc in recentDocs" :key="doc.name" @click="loadDocument(doc)">
              <div class="doc-item">
                <span class="doc-name">{{ doc.name }}</span>
                <span class="doc-date">{{ new Date(doc.lastModified).toLocaleString() }}</span>
              </div>
            </li>
          </ul>
          <p v-else class="empty-state">No saved documents yet.</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.app-container {
  display: flex;
  flex-direction: column;
  height: 100vh;
  font-family: 'Inter', sans-serif;
  overflow: hidden;
  background-color: #1e1e1e;
}

.top-nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 1.5rem;
  height: 60px;
  background-color: #252526;
  border-bottom: 1px solid #333;
  color: #fff;
  flex-shrink: 0;
}

.nav-left {
  display: flex;
  align-items: center;
  gap: 0.8rem;
}

.app-icon {
  width: 24px;
  height: 24px;
  color: #42b883;
}

.app-label {
  font-weight: 600;
  font-size: 1rem;
  letter-spacing: 0.5px;
}

.nav-center {
  flex: 1;
  display: flex;
  justify-content: center;
  margin: 0 2rem;
}

.doc-name-input {
  background: transparent;
  border: 1px solid transparent;
  color: #fff;
  font-size: 1rem;
  text-align: center;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  width: 100%;
  max-width: 300px;
  transition: border-color 0.2s, background-color 0.2s;
}

.doc-name-input:focus {
  outline: none;
  border-color: #555;
  background-color: #2d2d2d;
}

.nav-right {
  display: flex;
  gap: 0.5rem;
}

.icon-btn {
  background: transparent;
  border: none;
  color: #ccc;
  cursor: pointer;
  padding: 0.5rem;
  border-radius: 4px;
  transition: all 0.2s;
  display: flex;
  align-items: center;
  justify-content: center;
}

.icon-btn:hover {
  background-color: #333;
  color: #fff;
}

.icon-btn svg {
  width: 20px;
  height: 20px;
}

.main-content {
  display: flex;
  flex: 1;
  overflow: hidden;
  position: relative;
}

.editor-pane {
  background-color: #1e1e1e;
  border-right: none;
  display: flex;
  flex-direction: column;
}

.resize-handle {
  width: 5px;
  background-color: #333;
  cursor: col-resize;
  transition: background-color 0.2s;
  z-index: 10;
}

.resize-handle:hover,
.resize-handle:active {
  background-color: #007bff;
}

.preview-pane {
  flex: 1;
  background-color: #ffffff;
  padding: 2rem 3rem;
  overflow-y: auto;
  color: #24292e;
}

.editor-pane textarea {
  width: 100%;
  height: 100%;
  background-color: #1e1e1e;
  color: #d4d4d4;
  border: none;
  resize: none;
  font-family: 'Fira Code', 'Consolas', monospace;
  font-size: 14px;
  line-height: 1.6;
  padding: 1.5rem;
  outline: none;
}

#preview-content {
  max-width: 800px;
  margin: 0 auto;
  line-height: 1.7;
}

:deep(#preview-content h1) { font-size: 2.25em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em; margin-bottom: 0.8em; }
:deep(#preview-content h2) { font-size: 1.75em; border-bottom: 1px solid #eaecef; padding-bottom: 0.3em; margin-bottom: 0.8em; margin-top: 1.5em; }
:deep(#preview-content p) { margin-bottom: 1.2rem; }
:deep(#preview-content a) { color: #0366d6; text-decoration: none; }
:deep(#preview-content a:hover) { text-decoration: underline; }
:deep(#preview-content blockquote) { color: #6a737d; border-left: 0.25em solid #dfe2e5; padding: 0 1em; margin: 0 0 16px 0; }
:deep(#preview-content code) { padding: 0.2em 0.4em; margin: 0; font-size: 85%; background-color: rgba(27,31,35,0.05); border-radius: 3px; font-family: SFMono-Regular,Consolas,Liberation Mono,Menlo,monospace; }
:deep(#preview-content pre) { padding: 16px; overflow: auto; line-height: 1.45; background-color: #f6f8fa; border-radius: 3px; }
:deep(#preview-content pre code) { display: inline; max-width: auto; padding: 0; margin: 0; overflow: visible; line-height: inherit; word-wrap: normal; background-color: initial; border: 0; }
:deep(#preview-content ul), :deep(#preview-content ol) { padding-left: 2em; margin-bottom: 1rem; }
:deep(#preview-content li) { margin-bottom: 0.25rem; }
:deep(#preview-content table) { border-collapse: collapse; width: 100%; margin-bottom: 1rem; }
:deep(#preview-content th), :deep(#preview-content td) { padding: 6px 13px; border: 1px solid #dfe2e5; }
:deep(#preview-content tr:nth-child(2n)) { background-color: #f6f8fa; }

.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(0, 0, 0, 0.5);
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 1000;
}

.modal {
  background-color: #252526;
  color: #fff;
  width: 500px;
  max-width: 90%;
  border-radius: 8px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.5);
  display: flex;
  flex-direction: column;
}

.modal-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #333;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.modal-header h2 {
  margin: 0;
  font-size: 1.25rem;
}

.close-btn {
  background: none;
  border: none;
  color: #ccc;
  font-size: 1.5rem;
  cursor: pointer;
}

.modal-body {
  padding: 1rem 1.5rem;
  max-height: 400px;
  overflow-y: auto;
}

.doc-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.doc-list li {
  padding: 0.8rem;
  border-bottom: 1px solid #333;
  cursor: pointer;
  transition: background-color 0.2s;
}

.doc-list li:hover {
  background-color: #333;
}

.doc-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.doc-name {
  font-weight: 500;
}

.doc-date {
  font-size: 0.85rem;
  color: #888;
}

.empty-state {
  text-align: center;
  color: #888;
  padding: 2rem 0;
}
</style>
