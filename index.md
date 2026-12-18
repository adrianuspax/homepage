---
layout: default
title: Home
---

<div class="home-header">
  <div class="header-brand">
    <h1>&#126;/home</h1>
    <span id="terminal-clock" class="terminal-clock" aria-live="off"></span>
  </div>
  <div class="header-tools">
    <button type="button" id="keypad-open-btn" class="keypad-trigger-btn" title="Abrir teclado alfanumérico (Alt+K)" aria-haspopup="dialog" aria-controls="keypad-modal">123 / ABC</button>
    <input type="search" id="link-filter" class="filter-input" placeholder="Filtrar (/ + Enter)" aria-label="Filtrar links" autocomplete="off">
  </div>
</div>

<div class="top-bars" id="top-bars">
  <div class="bar-tabs" role="tablist" aria-label="Ferramentas rápidas">
    {% if site.data.buscadores and site.data.buscadores.size > 0 %}
    <button type="button" class="bar-tab is-active" role="tab" aria-selected="true" data-tab="search" title="Busca na internet (Alt+1)">Busca <kbd>Alt+1</kbd></button>
    {% endif %}
    {% if site.data.ias and site.data.ias.size > 0 %}
    <button type="button" class="bar-tab" role="tab" aria-selected="false" data-tab="ai" title="Perguntar à IA (Alt+2)">IA <kbd>Alt+2</kbd></button>
    {% endif %}
    {% if site.data.tradutores and site.data.tradutores.size > 0 %}
    <button type="button" class="bar-tab" role="tab" aria-selected="false" data-tab="translate" title="Tradutor EN ↔ PT (Alt+3)">Tradutor <kbd>Alt+3</kbd></button>
    {% endif %}
  </div>
  {% if site.data.buscadores and site.data.buscadores.size > 0 %}
  <div class="bar-panel" data-panel="search">
    <form class="web-search" id="web-search-form">
      <select id="search-engine" class="search-select" aria-label="Motor de busca">
      {% for engine in site.data.buscadores %}
        <option value="{{ engine.url }}"{% if engine.default %} selected{% endif %}>{{ engine.name }}</option>
      {% endfor %}
      </select>
      <input type="search" id="search-query" class="search-input" placeholder="Buscar na internet..." aria-label="Termo de busca" autocomplete="off" autofocus>
      <button type="submit" class="search-btn">Buscar</button>
    </form>
  </div>
  {% endif %}
  {% if site.data.ias and site.data.ias.size > 0 %}
  <div class="bar-panel" data-panel="ai" style="display: none;">
    <div class="ai-bar-group">
      <form class="web-search ai-search" id="ai-search-form">
        <select id="ai-engine" class="search-select" aria-label="Inteligência Artificial">
        {% for ai in site.data.ias %}
          <option value="{{ ai.url }}"{% if ai.copy_prompt %} data-copy="true"{% endif %}{% if ai.default %} selected{% endif %}>{{ ai.name }}</option>
        {% endfor %}
        </select>
        <input type="search" id="ai-query" class="search-input" placeholder="Perguntar à IA..." aria-label="Pergunta para a IA" autocomplete="off">
        <button type="submit" class="search-btn">Perguntar</button>
      </form>
      <p id="ai-copy-hint" class="ai-hint" style="display: none;"></p>
    </div>
  </div>
  {% endif %}
  {% if site.data.tradutores and site.data.tradutores.size > 0 %}
  <div class="bar-panel" data-panel="translate" style="display: none;">
    <div class="translate-bar-group">
      <form class="web-search translate-search" id="translate-form">
        <select id="translate-service" class="search-select" aria-label="Serviço de tradução">
        {% for tr in site.data.tradutores %}
          <option value="{{ tr.name }}" data-en-pt="{{ tr.en_to_pt }}" data-pt-en="{{ tr.pt_to_en }}"{% if tr.default %} selected{% endif %}>{{ tr.name }}</option>
        {% endfor %}
        </select>
        <select id="translate-dir" class="search-select translate-dir-select" aria-label="Direção da tradução" title="Direção do idioma">
          <option value="auto" selected>Auto (EN↔PT)</option>
          <option value="en-pt">EN → PT</option>
          <option value="pt-en">PT → EN</option>
        </select>
        <input type="search" id="translate-query" class="search-input" placeholder="Traduzir (inglês ↔ português)..." aria-label="Texto para traduzir" autocomplete="off">
        <button type="button" id="translate-ext-btn" class="search-btn translate-ext-btn" title="Abrir direto em nova aba (Ctrl+Enter)" aria-label="Abrir tradutor em nova aba">↗</button>
        <button type="submit" class="search-btn">Traduzir</button>
      </form>
      <div id="translate-result-box" class="translate-result" style="display: none;">
        <div class="translate-result-header">
          <button type="button" id="translate-flip-btn" class="translate-badge" title="Clique para inverter a direção">EN → PT ⇄</button>
          <div class="translate-result-actions">
            <button type="button" id="translate-copy-btn" class="translate-action-btn">Copiar</button>
            <button type="button" id="translate-open-result-btn" class="translate-action-btn">Abrir ↗</button>
            <button type="button" id="translate-close-btn" class="translate-action-btn" title="Fechar" aria-label="Fechar">✕</button>
          </div>
        </div>
        <div id="translate-result-text" class="translate-result-text"></div>
      </div>
    </div>
  </div>
  {% endif %}
</div>

<div id="links-container">
{% if site.data.mais_acessados and site.data.mais_acessados.size > 0 %}
<section class="quick-section" id="quick-section">
  <h2 class="category-title">Mais acessados</h2>
  <div class="quick-grid">
  {% for item in site.data.mais_acessados %}
    {% assign icon_file = item.icon | default: "link.svg" %}
    <a class="quick-btn" href="{{ item.url }}" title="{{ item.name }}" aria-label="{{ item.name }}" data-name="{{ item.name | downcase }}"{% unless item.new_tab == false %} target="_blank" rel="noopener noreferrer"{% endunless %}>
      <img class="quick-icon" src="{{ '/assets/icons/' | append: icon_file | relative_url }}" alt="{{ item.name }}" loading="lazy">
    </a>
  {% endfor %}
  </div>
</section>
{% endif %}

{% for group in site.data.links %}
<section class="category-section" data-category="{{ group.category | downcase }}">
  <h2 class="category-title category-toggle" role="button" tabindex="0" aria-expanded="true" title="Clique para recolher ou expandir">
    <span class="category-label">{{ group.category }}</span>
    <span class="category-count">({{ group.items.size }})</span>
  </h2>
  <div class="links-grid">
  {% for item in group.items %}
    {% assign icon_file = item.icon | default: "link.svg" %}
    <a class="link-card" href="{{ item.url }}" data-name="{{ item.name | downcase }}"{% unless item.new_tab == false %} target="_blank" rel="noopener noreferrer"{% endunless %}>
      <img class="link-icon" src="{{ '/assets/icons/' | append: icon_file | relative_url }}" alt="{{ item.name }}" loading="lazy">
      <span class="link-name">{{ item.name }}</span>
    </a>
  {% endfor %}
  </div>
</section>
{% endfor %}

<footer class="home-footer">
<details class="others-section" id="others-section">
  <summary class="others-toggle">Outros</summary>
  {% if site.data.outros and site.data.outros.size > 0 %}
  <div class="others-list">
  {% for item in site.data.outros %}
    <a class="other-link" href="{{ item.url }}" data-name="{{ item.name | downcase }}"{% unless item.new_tab == false %} target="_blank" rel="noopener noreferrer"{% endunless %}>{{ item.name }}</a>
  {% endfor %}
  </div>
  {% else %}
  <p class="others-empty">Nenhum link cadastrado em <code>_data/outros.yml</code>.</p>
  {% endif %}
</details>
</footer>
</div>

<div id="keypad-modal" class="keypad-modal" role="dialog" aria-modal="true" aria-labelledby="keypad-title" style="display: none;">
  <div class="keypad-dialog">
    <div class="keypad-header">
      <span id="keypad-title" class="keypad-title">Teclado Alfanumérico</span>
      <button type="button" id="keypad-close-btn" class="keypad-close-btn" aria-label="Fechar teclado" title="Fechar (Esc)">✕</button>
    </div>
    <div class="keypad-display-row">
      <input type="text" id="keypad-output" class="keypad-output" inputmode="none" placeholder="Números..." aria-label="Resultado numérico" autocomplete="off" spellcheck="false">
      <button type="button" id="keypad-copy-btn" class="keypad-copy-btn" title="Copiar números (Enter)">Copiar</button>
    </div>
    <div class="keypad-grid">
      <button type="button" class="keypad-key" data-digit="1"><span class="key-num">1</span><span class="key-abc">&nbsp;</span></button>
      <button type="button" class="keypad-key" data-digit="2"><span class="key-num">2</span><span class="key-abc">ABC</span></button>
      <button type="button" class="keypad-key" data-digit="3"><span class="key-num">3</span><span class="key-abc">DEF</span></button>
      <button type="button" class="keypad-key" data-digit="4"><span class="key-num">4</span><span class="key-abc">GHI</span></button>
      <button type="button" class="keypad-key" data-digit="5"><span class="key-num">5</span><span class="key-abc">JKL</span></button>
      <button type="button" class="keypad-key" data-digit="6"><span class="key-num">6</span><span class="key-abc">MNO</span></button>
      <button type="button" class="keypad-key" data-digit="7"><span class="key-num">7</span><span class="key-abc">PQRS</span></button>
      <button type="button" class="keypad-key" data-digit="8"><span class="key-num">8</span><span class="key-abc">TUV</span></button>
      <button type="button" class="keypad-key" data-digit="9"><span class="key-num">9</span><span class="key-abc">WXYZ</span></button>
      <button type="button" class="keypad-key keypad-fn" data-action="clear" title="Limpar tudo"><span class="key-fn-main">C</span><span class="key-abc">Limpar</span></button>
      <button type="button" class="keypad-key" data-digit="0"><span class="key-num">0</span><span class="key-abc">+</span></button>
      <button type="button" class="keypad-key keypad-fn" data-action="backspace" title="Apagar último dígito"><span class="key-fn-main">⌫</span><span class="key-abc">Apagar</span></button>
    </div>
  </div>
</div>

<script>
(function () {
  var clockEl = document.getElementById('terminal-clock');
  if (clockEl) {
    var days = ['dom', 'seg', 'ter', 'qua', 'qui', 'sex', 'sáb'];
    var months = ['jan', 'fev', 'mar', 'abr', 'mai', 'jun', 'jul', 'ago', 'set', 'out', 'nov', 'dez'];
    function updateClock() {
      var now = new Date();
      var hh = String(now.getHours()).padStart(2, '0');
      var mm = String(now.getMinutes()).padStart(2, '0');
      clockEl.textContent = days[now.getDay()] + ', ' + now.getDate() + ' ' + months[now.getMonth()] + ' • ' + hh + ':' + mm;
    }
    updateClock();
    setInterval(updateClock, 15000);
  }

  var tabBtns = document.querySelectorAll('.bar-tab');
  var tabPanels = document.querySelectorAll('.bar-panel');
  var tabInputIds = { search: 'search-query', ai: 'ai-query', translate: 'translate-query' };

  function activateTab(tabName, shouldFocus) {
    tabBtns.forEach(function (btn) {
      var active = btn.getAttribute('data-tab') === tabName;
      btn.classList.toggle('is-active', active);
      btn.setAttribute('aria-selected', active ? 'true' : 'false');
    });
    tabPanels.forEach(function (panel) {
      var active = panel.getAttribute('data-panel') === tabName;
      panel.style.display = active ? '' : 'none';
    });
    if (shouldFocus && tabInputIds[tabName]) {
      var targetInput = document.getElementById(tabInputIds[tabName]);
      if (targetInput) targetInput.focus();
    }
  }

  tabBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      activateTab(btn.getAttribute('data-tab'), true);
    });
  });

  var storageKey = 'homepage_collapsed_cats';
  var collapsedCats = {};
  try {
    var saved = localStorage.getItem(storageKey);
    if (saved) collapsedCats = JSON.parse(saved) || {};
  } catch (err) {}

  function saveCollapsed() {
    try {
      localStorage.setItem(storageKey, JSON.stringify(collapsedCats));
    } catch (err) {}
  }

  document.querySelectorAll('.category-section').forEach(function (sec) {
    var catKey = sec.getAttribute('data-category') || '';
    var toggle = sec.querySelector('.category-toggle');
    if (!toggle) return;
    if (collapsedCats[catKey]) {
      sec.classList.add('is-collapsed');
      toggle.setAttribute('aria-expanded', 'false');
    }
    function toggleCategory() {
      var collapsed = sec.classList.toggle('is-collapsed');
      toggle.setAttribute('aria-expanded', collapsed ? 'false' : 'true');
      if (collapsed) {
        collapsedCats[catKey] = true;
      } else {
        delete collapsedCats[catKey];
      }
      saveCollapsed();
    }
    toggle.addEventListener('click', toggleCategory);
    toggle.addEventListener('keydown', function (e) {
      if (e.key === 'Enter' || e.key === ' ') {
        e.preventDefault();
        toggleCategory();
      }
    });
  });

  var input = document.getElementById('link-filter');
  var linksContainer = document.getElementById('links-container');
  var firstMatchEl = null;
  if (!input) return;

  function applyFilter() {
    var q = input.value.trim().toLowerCase();
    if (linksContainer) {
      linksContainer.classList.toggle('is-filtering', q !== '');
    }
    if (firstMatchEl) {
      firstMatchEl.classList.remove('first-match');
      firstMatchEl = null;
    }

    var firstQuick = null;
    var firstCard = null;
    var firstOther = null;

    var quickSection = document.getElementById('quick-section');
    if (quickSection) {
      var quickBtns = quickSection.querySelectorAll('.quick-btn');
      var quickVisible = 0;
      quickBtns.forEach(function (btn) {
        var name = btn.getAttribute('data-name') || '';
        var show = q === '' || name.indexOf(q) !== -1;
        btn.style.display = show ? '' : 'none';
        if (show) {
          quickVisible++;
          if (!firstQuick) firstQuick = btn;
        }
      });
      quickSection.style.display = quickVisible > 0 ? '' : 'none';
    }

    var sections = document.querySelectorAll('.category-section');
    sections.forEach(function (section) {
      var cat = section.getAttribute('data-category') || '';
      var catMatch = q !== '' && cat.indexOf(q) !== -1;
      var cards = section.querySelectorAll('.link-card');
      var visibleCount = 0;

      cards.forEach(function (card) {
        var name = card.getAttribute('data-name') || '';
        var show = q === '' || catMatch || name.indexOf(q) !== -1;
        card.style.display = show ? '' : 'none';
        if (show) {
          visibleCount++;
          if (!firstCard) firstCard = card;
        }
      });

      section.style.display = visibleCount > 0 ? '' : 'none';
    });

    var othersSection = document.getElementById('others-section');
    if (othersSection) {
      var otherLinks = othersSection.querySelectorAll('.other-link');
      if (otherLinks.length > 0) {
        var othersVisible = 0;
        otherLinks.forEach(function (link) {
          var name = link.getAttribute('data-name') || '';
          var show = q === '' || name.indexOf(q) !== -1;
          link.style.display = show ? '' : 'none';
          if (show) {
            othersVisible++;
            if (!firstOther) firstOther = link;
          }
        });
        othersSection.style.display = othersVisible > 0 ? '' : 'none';
        if (q !== '' && othersVisible > 0) {
          othersSection.open = true;
        } else if (q === '') {
          othersSection.open = false;
        }
      }
    }

    if (q !== '') {
      firstMatchEl = firstCard || firstQuick || firstOther;
      if (firstMatchEl) {
        firstMatchEl.classList.add('first-match');
      }
    }
  }

  input.addEventListener('input', applyFilter);
  input.addEventListener('keydown', function (e) {
    if (e.key === 'Enter' && firstMatchEl) {
      e.preventDefault();
      if (firstMatchEl.target === '_blank') {
        window.open(firstMatchEl.href, '_blank', 'noopener,noreferrer');
      } else {
        window.location.href = firstMatchEl.href;
      }
    }
  });

  document.addEventListener('keydown', function (e) {
    if (e.altKey && !e.ctrlKey && !e.metaKey) {
      var k = (e.key || '').toLowerCase();
      if (k === '1') {
        e.preventDefault();
        activateTab('search', true);
        return;
      } else if (k === '2') {
        e.preventDefault();
        activateTab('ai', true);
        return;
      } else if (k === '3') {
        e.preventDefault();
        activateTab('translate', true);
        return;
      } else if (k === 'k') {
        var kpBtn = document.getElementById('keypad-open-btn');
        var kpMod = document.getElementById('keypad-modal');
        if (kpBtn && kpMod) {
          e.preventDefault();
          if (kpMod.style.display === 'none') {
            kpBtn.click();
          } else {
            var kpCls = document.getElementById('keypad-close-btn');
            if (kpCls) kpCls.click();
          }
          return;
        }
      }
    }
    var kpModal = document.getElementById('keypad-modal');
    if (kpModal && kpModal.style.display !== 'none') return;
    var tag = document.activeElement ? document.activeElement.tagName : '';
    var isEditing = tag === 'INPUT' || tag === 'SELECT' || tag === 'TEXTAREA';
    if (e.key === '/' && !isEditing) {
      e.preventDefault();
      input.focus();
    } else if (e.key === 'Escape' && document.activeElement === input) {
      input.value = '';
      applyFilter();
      input.blur();
    }
  });

  var searchForm = document.getElementById('web-search-form');
  var searchEngine = document.getElementById('search-engine');
  var searchQuery = document.getElementById('search-query');
  if (searchForm && searchEngine && searchQuery) {
    searchQuery.focus();
    searchForm.addEventListener('submit', function (e) {
      e.preventDefault();
      var q = searchQuery.value.trim();
      if (!q) {
        searchQuery.focus();
        return;
      }
      var tpl = searchEngine.value;
      var encoded = encodeURIComponent(q);
      var target = tpl.indexOf('{q}') !== -1 ? tpl.split('{q}').join(encoded) : tpl + encoded;
      window.open(target, '_blank', 'noopener,noreferrer');
    });
  }

  function copyToClipboard(text) {
    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(text).catch(function () {});
    } else {
      var ta = document.createElement('textarea');
      ta.value = text;
      ta.style.position = 'fixed';
      ta.style.opacity = '0';
      document.body.appendChild(ta);
      ta.select();
      try { document.execCommand('copy'); } catch (err) {}
      document.body.removeChild(ta);
    }
  }

  var aiForm = document.getElementById('ai-search-form');
  var aiEngine = document.getElementById('ai-engine');
  var aiQuery = document.getElementById('ai-query');
  var aiHint = document.getElementById('ai-copy-hint');
  if (aiForm && aiEngine && aiQuery) {
    function updateAiHint(copied) {
      if (!aiHint) return;
      var opt = aiEngine.options[aiEngine.selectedIndex];
      var needsCopy = opt && opt.getAttribute('data-copy') === 'true';
      if (!needsCopy) {
        aiHint.style.display = 'none';
        aiHint.textContent = '';
      } else {
        aiHint.style.display = '';
        aiHint.textContent = copied
          ? 'Pergunta copiada! Basta colar (Ctrl+V) e enviar na aba aberta.'
          : 'Este app não aceita pergunta via URL: ao enviar, o texto será copiado automaticamente para colar com Ctrl+V.';
      }
    }

    aiEngine.addEventListener('change', function () {
      updateAiHint(false);
    });
    updateAiHint(false);

    aiForm.addEventListener('submit', function (e) {
      e.preventDefault();
      var q = aiQuery.value.trim();
      if (!q) {
        aiQuery.focus();
        return;
      }
      var opt = aiEngine.options[aiEngine.selectedIndex];
      var needsCopy = opt && opt.getAttribute('data-copy') === 'true';
      var tpl = aiEngine.value;
      if (needsCopy) {
        copyToClipboard(q);
        updateAiHint(true);
        window.open(tpl, '_blank', 'noopener,noreferrer');
      } else {
        var encoded = encodeURIComponent(q);
        var target = tpl.indexOf('{q}') !== -1 ? tpl.split('{q}').join(encoded) : tpl + encoded;
        window.open(target, '_blank', 'noopener,noreferrer');
      }
    });
  }

  var trForm = document.getElementById('translate-form');
  var trService = document.getElementById('translate-service');
  var trDir = document.getElementById('translate-dir');
  var trQuery = document.getElementById('translate-query');
  var trExtBtn = document.getElementById('translate-ext-btn');
  var trBox = document.getElementById('translate-result-box');
  var trText = document.getElementById('translate-result-text');
  var trFlipBtn = document.getElementById('translate-flip-btn');
  var trCopyBtn = document.getElementById('translate-copy-btn');
  var trOpenResBtn = document.getElementById('translate-open-result-btn');
  var trCloseBtn = document.getElementById('translate-close-btn');

  if (trForm && trService && trDir && trQuery) {
    var translatorCache = {};
    var detectorInstance = null;
    var lastSourceText = '';
    var lastTranslatedText = '';
    var lastResolvedDir = 'en-pt';

    var ptWords = {
      'que':1,'nao':1,'para':1,'com':1,'uma':1,'por':1,'mais':1,'como':1,'mas':1,'foi':1,
      'ele':1,'ela':1,'das':1,'dos':1,'tem':1,'seu':1,'sua':1,'ser':1,'quando':1,'muito':1,
      'nos':1,'esta':1,'tambem':1,'pelo':1,'pela':1,'ate':1,'isso':1,'entre':1,'era':1,
      'depois':1,'sem':1,'mesmo':1,'aos':1,'ter':1,'seus':1,'quem':1,'nas':1,'esse':1,
      'eles':1,'voce':1,'tinha':1,'foram':1,'essa':1,'num':1,'nem':1,'suas':1,'meu':1,
      'minha':1,'numa':1,'pelos':1,'elas':1,'qual':1,'tenho':1,'dele':1,'dela':1,'este':1,
      'estou':1,'estamos':1,'sim':1,'obrigado':1,'obrigada':1,'bom':1,'boa':1,'dia':1,
      'noite':1,'tarde':1,'hoje':1,'ontem':1,'onde':1,'porque':1,'tudo':1,'nada':1,'algo':1,
      'sempre':1,'nunca':1,'agora':1,'aqui':1,'bem':1,'mal':1,'como':1,'fazer':1,'pode':1
    };
    var enWords = {
      'the':1,'and':1,'that':1,'have':1,'for':1,'not':1,'with':1,'you':1,'this':1,'but':1,
      'his':1,'from':1,'they':1,'say':1,'her':1,'she':1,'will':1,'one':1,'all':1,'would':1,
      'there':1,'their':1,'what':1,'out':1,'about':1,'who':1,'get':1,'which':1,'when':1,
      'make':1,'can':1,'like':1,'time':1,'just':1,'him':1,'know':1,'take':1,'people':1,
      'into':1,'year':1,'your':1,'good':1,'some':1,'could':1,'them':1,'see':1,'other':1,
      'than':1,'then':1,'now':1,'look':1,'only':1,'come':1,'its':1,'over':1,'think':1,'also':1,
      'back':1,'after':1,'use':1,'two':1,'how':1,'our':1,'work':1,'first':1,'well':1,'way':1,
      'even':1,'new':1,'want':1,'because':1,'any':1,'these':1,'give':1,'day':1,'most':1,
      'are':1,'was':1,'were':1,'been':1,'has':1,'had':1,'does':1,'did':1,'should':1,'here':1,
      'where':1,'why':1,'very':1,'much':1,'many':1,'more':1,'less':1,'hello':1,'thanks':1,'please':1
    };

    function detectLangSync(text) {
      if (/[ãõçáéíóúâêôà]/i.test(text)) return 'pt';
      var words = text.toLowerCase().split(/[^a-z']+/).filter(Boolean);
      var ptScore = 0;
      var enScore = 0;
      for (var i = 0; i < words.length; i++) {
        var w = words[i];
        if (ptWords[w]) ptScore += 2;
        if (enWords[w]) enScore += 2;
        if (/(cao|coes|mente|dade|nho|nha|lho|lha|inho|inha|ando|endo|indo|avel|ivel|eiro|eira)$/.test(w)) ptScore += 1.5;
        if (/(ing|tion|ness|ould|ght|ful|less|'s|'t|'re|'ve|'ll)$/.test(w) || /^(th|wh|sh|kn|wr)/.test(w)) enScore += 1.5;
      }
      return ptScore > enScore ? 'pt' : 'en';
    }

    async function resolveDirAsync(text) {
      if (trDir.value === 'en-pt' || trDir.value === 'pt-en') return trDir.value;
      if (/[ãõçáéíóúâêôà]/i.test(text)) return 'pt-en';
      if ('LanguageDetector' in window) {
        try {
          var avail = LanguageDetector.availability ? await LanguageDetector.availability() : 'available';
          if (avail !== 'unavailable' && avail !== 'no') {
            if (!detectorInstance) {
              detectorInstance = await LanguageDetector.create();
            }
            var results = await detectorInstance.detect(text);
            if (results && results.length) {
              for (var i = 0; i < results.length; i++) {
                var lang = (results[i].detectedLanguage || '').toLowerCase();
                var conf = results[i].confidence || 0;
                if (conf >= 0.45 && (lang === 'pt' || lang.indexOf('pt-') === 0)) return 'pt-en';
                if (conf >= 0.45 && (lang === 'en' || lang.indexOf('en-') === 0)) return 'en-pt';
              }
            }
          }
        } catch (err) {}
      }
      return detectLangSync(text) === 'pt' ? 'pt-en' : 'en-pt';
    }

    function updateOpenBtnLabel() {
      if (!trOpenResBtn) return;
      var opt = trService.options[trService.selectedIndex];
      var sName = opt ? opt.value : 'Tradutor';
      trOpenResBtn.textContent = 'Abrir no ' + sName + ' ↗';
    }
    trService.addEventListener('change', updateOpenBtnLabel);
    updateOpenBtnLabel();

    function openExternalTranslator(text, forcedDir) {
      var q = (text || '').trim();
      if (!q) {
        trQuery.focus();
        return;
      }
      var dir = forcedDir || (trDir.value !== 'auto' ? trDir.value : (detectLangSync(q) === 'pt' ? 'pt-en' : 'en-pt'));
      var opt = trService.options[trService.selectedIndex];
      var tpl = dir === 'pt-en' ? opt.getAttribute('data-pt-en') : opt.getAttribute('data-en-pt');
      var encoded = encodeURIComponent(q);
      if (tpl.indexOf('deepl.com') !== -1 && tpl.indexOf('#') !== -1) {
        encoded = encoded.replace(/%2F/gi, '%252F');
      }
      var target = tpl.indexOf('{q}') !== -1 ? tpl.split('{q}').join(encoded) : tpl + encoded;
      window.open(target, '_blank', 'noopener,noreferrer');
    }

    async function runInlineTranslation(text, forcedDir) {
      var q = (text || '').trim();
      if (!q) {
        trQuery.focus();
        return;
      }
      if (!('Translator' in window)) {
        openExternalTranslator(q, forcedDir);
        return;
      }
      lastSourceText = q;
      lastTranslatedText = '';
      if (trBox && trText) {
        trBox.style.display = '';
        trText.textContent = 'Traduzindo...';
      }
      try {
        var dir = forcedDir || await resolveDirAsync(q);
        lastResolvedDir = dir;
        var parts = dir.split('-');
        var src = parts[0];
        var tgt = parts[1];
        if (trFlipBtn) {
          trFlipBtn.textContent = src.toUpperCase() + ' → ' + tgt.toUpperCase() + ' ⇄';
        }
        var avail = Translator.availability
          ? await Translator.availability({ sourceLanguage: src, targetLanguage: tgt })
          : 'available';
        if (avail === 'unavailable' || avail === 'no') {
          if (trText) {
            trText.textContent = 'Tradução local indisponível neste navegador. Use o botão "Abrir ↗" acima para abrir no serviço externo.';
          }
          return;
        }
        var cacheKey = src + '-' + tgt;
        if (!translatorCache[cacheKey]) {
          translatorCache[cacheKey] = await Translator.create({
            sourceLanguage: src,
            targetLanguage: tgt,
            monitor: function (m) {
              m.addEventListener('downloadprogress', function (ev) {
                if (trText && ev.total) {
                  var pct = Math.round((ev.loaded / ev.total) * 100);
                  trText.textContent = 'Baixando pacote local de idioma (' + pct + '%)...';
                }
              });
            }
          });
        }
        var result = await translatorCache[cacheKey].translate(q);
        lastTranslatedText = result;
        if (trText) trText.textContent = result;
      } catch (err) {
        if (trText) {
          trText.textContent = 'Não foi possível traduzir localmente. Clique em "Abrir ↗" para abrir no tradutor externo.';
        }
      }
    }

    trForm.addEventListener('submit', function (e) {
      e.preventDefault();
      runInlineTranslation(trQuery.value);
    });

    if (trExtBtn) {
      trExtBtn.addEventListener('click', function () {
        openExternalTranslator(trQuery.value);
      });
    }

    trQuery.addEventListener('keydown', function (e) {
      if (e.key === 'Enter' && (e.ctrlKey || e.metaKey)) {
        e.preventDefault();
        openExternalTranslator(trQuery.value);
      } else if (e.key === 'Escape' && trBox && trBox.style.display !== 'none') {
        trBox.style.display = 'none';
      }
    });

    if (trFlipBtn) {
      trFlipBtn.addEventListener('click', function () {
        if (!lastSourceText) return;
        var nextDir = lastResolvedDir === 'en-pt' ? 'pt-en' : 'en-pt';
        runInlineTranslation(lastSourceText, nextDir);
      });
    }

    if (trCopyBtn) {
      trCopyBtn.addEventListener('click', function () {
        if (!lastTranslatedText) return;
        copyToClipboard(lastTranslatedText);
        var prev = trCopyBtn.textContent;
        trCopyBtn.textContent = 'Copiado!';
        setTimeout(function () { trCopyBtn.textContent = prev; }, 1600);
      });
    }

    if (trOpenResBtn) {
      trOpenResBtn.addEventListener('click', function () {
        openExternalTranslator(lastSourceText || trQuery.value, lastResolvedDir);
      });
    }

    if (trCloseBtn && trBox) {
      trCloseBtn.addEventListener('click', function () {
        trBox.style.display = 'none';
      });
    }
  }

  var kpOpenBtn = document.getElementById('keypad-open-btn');
  var kpModal = document.getElementById('keypad-modal');
  var kpCloseBtn = document.getElementById('keypad-close-btn');
  var kpOutput = document.getElementById('keypad-output');
  var kpCopyBtn = document.getElementById('keypad-copy-btn');

  if (kpOpenBtn && kpModal && kpOutput && kpCopyBtn) {
    var t9Map = {
      'a':'2','b':'2','c':'2',
      'd':'3','e':'3','f':'3',
      'g':'4','h':'4','i':'4',
      'j':'5','k':'5','l':'5',
      'm':'6','n':'6','o':'6',
      'p':'7','q':'7','r':'7','s':'7',
      't':'8','u':'8','v':'8',
      'w':'9','x':'9','y':'9','z':'9'
    };

    function toT9Digits(str) {
      var clean = str;
      if (clean.normalize) {
        clean = clean.normalize('NFD').replace(/[\u0300-\u036f]/g, '');
      }
      var out = '';
      for (var i = 0; i < clean.length; i++) {
        var ch = clean.charAt(i).toLowerCase();
        if (ch >= '0' && ch <= '9') {
          out += ch;
        } else if (t9Map[ch]) {
          out += t9Map[ch];
        }
      }
      return out;
    }

    function flashKey(digit) {
      var btn = kpModal.querySelector('.keypad-key[data-digit="' + digit + '"]');
      if (!btn) return;
      btn.classList.add('key-flash');
      setTimeout(function () { btn.classList.remove('key-flash'); }, 140);
    }

    function openKeypad() {
      kpModal.style.display = 'flex';
      kpOutput.value = '';
      kpOutput.focus();
    }

    function closeKeypad() {
      kpOutput.value = '';
      kpModal.style.display = 'none';
    }

    function copyKeypadValue() {
      if (!kpOutput.value) return;
      copyToClipboard(kpOutput.value);
      var prev = kpCopyBtn.textContent;
      kpCopyBtn.textContent = 'Copiado!';
      setTimeout(function () { kpCopyBtn.textContent = prev; }, 1500);
    }

    kpOpenBtn.addEventListener('click', openKeypad);
    if (kpCloseBtn) kpCloseBtn.addEventListener('click', closeKeypad);

    kpModal.addEventListener('click', function (e) {
      if (e.target === kpModal) closeKeypad();
    });

    var kpKeys = kpModal.querySelectorAll('.keypad-key');
    kpKeys.forEach(function (btn) {
      btn.addEventListener('click', function () {
        var digit = btn.getAttribute('data-digit');
        var action = btn.getAttribute('data-action');
        if (digit !== null) {
          kpOutput.value += digit;
          flashKey(digit);
        } else if (action === 'backspace') {
          kpOutput.value = kpOutput.value.slice(0, -1);
        } else if (action === 'clear') {
          kpOutput.value = '';
        }
        kpOutput.focus();
      });
    });

    kpOutput.addEventListener('input', function () {
      var converted = toT9Digits(kpOutput.value);
      if (kpOutput.value !== converted) {
        kpOutput.value = converted;
      }
    });

    kpCopyBtn.addEventListener('click', copyKeypadValue);

    document.addEventListener('keydown', function (e) {
      if (kpModal.style.display === 'none') return;
      if (e.key === 'Escape') {
        e.preventDefault();
        closeKeypad();
        return;
      }
      if (e.key === 'Enter') {
        e.preventDefault();
        copyKeypadValue();
        return;
      }
      if (e.key.length === 1 && !e.ctrlKey && !e.metaKey && !e.altKey) {
        var mapped = toT9Digits(e.key);
        if (mapped) {
          flashKey(mapped);
          if (document.activeElement !== kpOutput) {
            e.preventDefault();
            kpOutput.value += mapped;
          }
        }
      } else if (e.key === 'Backspace' && document.activeElement !== kpOutput) {
        e.preventDefault();
        kpOutput.value = kpOutput.value.slice(0, -1);
      }
    });
  }
})();
</script>
