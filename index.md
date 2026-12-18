---
layout: default
title: Home
---

<div class="home-header">
  <h1>/home</h1>
  <input type="search" id="link-filter" class="filter-input" placeholder="Filtrar (/)" aria-label="Filtrar links" autocomplete="off">
</div>

<div class="top-bars">
{% if site.data.buscadores and site.data.buscadores.size > 0 %}
<form class="web-search" id="web-search-form">
  <select id="search-engine" class="search-select" aria-label="Motor de busca">
  {% for engine in site.data.buscadores %}
    <option value="{{ engine.url }}"{% if engine.default %} selected{% endif %}>{{ engine.name }}</option>
  {% endfor %}
  </select>
  <input type="search" id="search-query" class="search-input" placeholder="Buscar na internet..." aria-label="Termo de busca" autocomplete="off" autofocus>
  <button type="submit" class="search-btn">Buscar</button>
</form>
{% endif %}

{% if site.data.ias and site.data.ias.size > 0 %}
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
  <h2 class="category-title">{{ group.category }}</h2>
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

<script>
(function () {
  var input = document.getElementById('link-filter');
  if (!input) return;

  function applyFilter() {
    var q = input.value.trim().toLowerCase();

    var quickSection = document.getElementById('quick-section');
    if (quickSection) {
      var quickBtns = quickSection.querySelectorAll('.quick-btn');
      var quickVisible = 0;
      quickBtns.forEach(function (btn) {
        var name = btn.getAttribute('data-name') || '';
        var show = q === '' || name.indexOf(q) !== -1;
        btn.style.display = show ? '' : 'none';
        if (show) quickVisible++;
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
        if (show) visibleCount++;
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
          if (show) othersVisible++;
        });
        othersSection.style.display = othersVisible > 0 ? '' : 'none';
        if (q !== '' && othersVisible > 0) {
          othersSection.open = true;
        } else if (q === '') {
          othersSection.open = false;
        }
      }
    }
  }

  input.addEventListener('input', applyFilter);

  document.addEventListener('keydown', function (e) {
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
})();
</script>
