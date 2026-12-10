---
layout: default
title: Home
---

<div class="home-header">
  <h1>~/home</h1>
  <input type="search" id="link-filter" class="filter-input" placeholder="Filtrar (/)" aria-label="Filtrar links" autocomplete="off">
</div>

<div id="links-container">
{% if site.data.mais_acessados and site.data.mais_acessados.size > 0 %}
<section class="quick-section" id="quick-section">
  <h2 class="category-title">Mais acessados</h2>
  <div class="quick-grid">
  {% for item in site.data.mais_acessados %}
    {% assign icon_file = item.icon | default: "link.svg" %}
    <a class="quick-btn" href="{{ item.url }}" title="{{ item.name }}" aria-label="{{ item.name }}" data-name="{{ item.name | downcase }}"{% if item.new_tab %} target="_blank" rel="noopener noreferrer"{% endif %}>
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
    <a class="link-card" href="{{ item.url }}" data-name="{{ item.name | downcase }}"{% if item.new_tab %} target="_blank" rel="noopener noreferrer"{% endif %}>
      <img class="link-icon" src="{{ '/assets/icons/' | append: icon_file | relative_url }}" alt="{{ item.name }}" loading="lazy">
      <span class="link-name">{{ item.name }}</span>
    </a>
  {% endfor %}
  </div>
</section>
{% endfor %}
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
  }

  input.addEventListener('input', applyFilter);

  document.addEventListener('keydown', function (e) {
    if (e.key === '/' && document.activeElement !== input) {
      e.preventDefault();
      input.focus();
    } else if (e.key === 'Escape' && document.activeElement === input) {
      input.value = '';
      applyFilter();
      input.blur();
    }
  });
})();
</script>
