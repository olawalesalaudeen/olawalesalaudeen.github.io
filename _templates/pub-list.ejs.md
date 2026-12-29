```{=html}
<%
const preprints = items.filter(p => p.status === 'preprint');
const published = items.filter(p => p.status !== 'preprint');

preprints.sort((a, b) => (b.year || 0) - (a.year || 0));

const byYear = {};
for (const item of published) {
  const y = item.year || 'Other';
  if (!byYear[y]) byYear[y] = [];
  byYear[y].push(item);
}
const years = Object.keys(byYear).sort((a, b) => b - a);
let bibIdx = 0;

const tagLabels = {
  measurement: 'Measurement Evaluation',
  generalization: 'Generalization',
  intervention: 'Algorithms',
  applications: 'Applications AI & Society'
};

function tagsAttr(p) {
  return Array.isArray(p.tags) ? p.tags.join(' ') : '';
}

function authorsHtml(authors) {
  const escaped = String(authors || '')
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;');
  return escaped.replace(/Olawale (Elijah )?Salaudeen\*?/g, '<strong class="pub-self">$&</strong>');
}

function endPunct(text) {
  return /[.?!]$/.test(String(text || '').trim()) ? '' : '.';
}

function linkLabel(label, p) {
  if (label.toLowerCase() === 'paper' && String(p.venue || '').toLowerCase().includes('workshop')) {
    return 'workshop paper';
  }
  return label;
}
%>

<div class="pub-bar">
  <div class="pub-filter" role="group" aria-label="Filter papers by area">
    <button type="button" class="pub-filter-chip is-active" data-filter="all">All</button>
    <button type="button" class="pub-filter-chip" data-filter="generalization">Generalization</button>
    <button type="button" class="pub-filter-chip" data-filter="measurement">Evaluation</button>
    <button type="button" class="pub-filter-chip" data-filter="applications">AI &amp; Society</button>
  </div>
  <input type="search" id="pub-search-input" class="pub-search-input" placeholder="Search title, author, venue&hellip;" aria-label="Search papers" autocomplete="off">
</div>

<div class="pub-list">

<% if (preprints.length > 0) { %>
  <h2 class="pub-year">Preprints</h2>
  <% for (const p of preprints) { bibIdx++; %>
  <div class="pub-entry<%= p.featured ? ' pub-featured' : '' %>" id="<%= p.id %>" data-tags="<%= tagsAttr(p) %>">
    <div class="pub-cite">
      <span class="pub-title"><%= p.title %><%= endPunct(p.title) %></span>
      <span class="pub-authors"><%= authorsHtml(p.authors) %><% if (p.author_note) { %> <span class="pub-author-note">(<%= p.author_note %>)</span><% } %>.</span>
      <% if (p.venue || p.note || p.venue_suffix) { %><span class="pub-venue"><strong><%= p.venue %></strong><% if (p.note) { %><% const noteLower = p.note.toLowerCase(); const isAward = !noteLower.startsWith('preliminary') && !noteLower.startsWith('extended') && !noteLower.startsWith('abstract') && !noteLower.includes('review') && !noteLower.includes('to appear'); %><% if (isAward) { %> <span class="pub-note">(<%= p.note %>)</span><% } else { %>, <span class="pub-note-info"><%= p.note %></span><% } %><% } %><% if (p.venue_suffix) { %> <strong><%= p.venue_suffix %></strong><% } %>.</span><% } %>
    </div>
    <div class="pub-links">
    <% if (p.links && typeof p.links === 'object') {
      const linkEntries = Object.entries(p.links).filter(([k, v]) => v && v !== '#');
      for (const [label, url] of linkEntries) { %>
        <a href="<%= url %>" class="pub-link" target="_blank" rel="noopener"><%= linkLabel(label, p) %></a>
    <% } } %>
    <% if (p.bibtex) { %>
      <button class="pub-link bib-toggle" onclick="document.getElementById('bib-<%= bibIdx %>').classList.toggle('bib-visible')" aria-label="Toggle BibTeX">bib</button>
    <% } %>
    </div>
    <% if (p.bibtex) { %>
    <div class="bib-dropdown" id="bib-<%= bibIdx %>">
      <pre class="bib-content"><%= p.bibtex.trim() %></pre>
    </div>
    <% } %>
  </div>
  <% } %>
<% } %>

<% for (const year of years) { %>
  <h2 class="pub-year" data-year="<%= year %>"><%= year %></h2>
  <% for (const p of byYear[year]) { bibIdx++; %>
  <div class="pub-entry<%= p.featured ? ' pub-featured' : '' %>" id="<%= p.id %>" data-tags="<%= tagsAttr(p) %>">
    <div class="pub-cite">
      <span class="pub-title"><%= p.title %><%= endPunct(p.title) %></span>
      <span class="pub-authors"><%= authorsHtml(p.authors) %><% if (p.author_note) { %> <span class="pub-author-note">(<%= p.author_note %>)</span><% } %>.</span>
      <% if (p.venue || p.note || p.venue_suffix) { %><span class="pub-venue"><strong><%= p.venue %></strong><% if (p.note) { %><% const noteLower = p.note.toLowerCase(); const isAward = !noteLower.startsWith('preliminary') && !noteLower.startsWith('extended') && !noteLower.startsWith('abstract') && !noteLower.includes('review') && !noteLower.includes('to appear'); %><% if (isAward) { %> <span class="pub-note">(<%= p.note %>)</span><% } else { %>, <span class="pub-note-info"><%= p.note %></span><% } %><% } %><% if (p.venue_suffix) { %> <strong><%= p.venue_suffix %></strong><% } %>.</span><% } %>
    </div>
    <div class="pub-links">
    <% if (p.links && typeof p.links === 'object') {
      const linkEntries = Object.entries(p.links).filter(([k, v]) => v && v !== '#');
      for (const [label, url] of linkEntries) { %>
        <a href="<%= url %>" class="pub-link" target="_blank" rel="noopener"><%= linkLabel(label, p) %></a>
    <% } } %>
    <% if (p.bibtex) { %>
      <button class="pub-link bib-toggle" onclick="document.getElementById('bib-<%= bibIdx %>').classList.toggle('bib-visible')" aria-label="Toggle BibTeX">bib</button>
    <% } %>
    </div>
    <% if (p.bibtex) { %>
    <div class="bib-dropdown" id="bib-<%= bibIdx %>">
      <pre class="bib-content"><%= p.bibtex.trim() %></pre>
    </div>
    <% } %>
  </div>
  <% } %>
<% } %>

</div>

<p class="pub-no-results pub-hidden">No papers match your search.</p>

<script>
(function() {
  const filterBar = document.querySelector('.pub-filter');
  const list = document.querySelector('.pub-list');
  const searchInput = document.getElementById('pub-search-input');
  if (!filterBar || !list) return;

  const chips = filterBar.querySelectorAll('.pub-filter-chip');
  const entries = list.querySelectorAll('.pub-entry');
  const yearHeaders = list.querySelectorAll('.pub-year');
  const tagLabels = <%= JSON.stringify(tagLabels) %>;

  // Precompute the searchable text (title, authors, venue, topics, year/section).
  entries.forEach(e => {
    const parts = [];
    ['.pub-title', '.pub-authors', '.pub-venue'].forEach(sel => {
      const el = e.querySelector(sel);
      if (el) parts.push(el.textContent);
    });
    const tags = (e.dataset.tags || '').split(/\s+/).filter(Boolean);
    parts.push(...tags.map(t => tagLabels[t] || t));
    let h = e.previousElementSibling;
    while (h && !h.classList.contains('pub-year')) h = h.previousElementSibling;
    if (h) parts.push(h.textContent);
    e.dataset.search = parts.join(' ').toLowerCase();
  });

  // Multiple topic chips can be active at once and combine with AND logic;
  // a non-empty search overrides the chips and matches every typed term.
  const activeTags = new Set();
  let query = '';

  function apply() {
    const terms = query ? query.split(/\s+/) : [];
    entries.forEach(e => {
      let show;
      if (terms.length) {
        const hay = e.dataset.search || '';
        show = terms.every(t => hay.includes(t));
      } else {
        const tags = (e.getAttribute('data-tags') || '').split(/\s+/).filter(Boolean);
        show = activeTags.size === 0 || Array.from(activeTags).every(t => tags.includes(t));
      }
      e.classList.toggle('pub-hidden', !show);
    });
    yearHeaders.forEach(h => {
      let next = h.nextElementSibling;
      let hasVisible = false;
      while (next && !next.classList.contains('pub-year')) {
        if (next.classList.contains('pub-entry') && !next.classList.contains('pub-hidden')) {
          hasVisible = true; break;
        }
        next = next.nextElementSibling;
      }
      h.classList.toggle('pub-hidden', !hasVisible);
    });
    const noResults = document.querySelector('.pub-no-results');
    if (noResults) {
      const anyVisible = Array.prototype.some.call(entries, e => !e.classList.contains('pub-hidden'));
      noResults.classList.toggle('pub-hidden', anyVisible);
    }
  }

  function syncChips() {
    chips.forEach(c => {
      const f = c.getAttribute('data-filter');
      if (f === 'all') c.classList.toggle('is-active', activeTags.size === 0);
      else c.classList.toggle('is-active', activeTags.has(f));
    });
  }

  function clearSearch() {
    if (searchInput) searchInput.value = '';
    query = '';
  }

  chips.forEach(chip => {
    chip.addEventListener('click', () => {
      clearSearch();
      const f = chip.getAttribute('data-filter');
      if (f === 'all') {
        activeTags.clear();
      } else {
        if (activeTags.has(f)) activeTags.delete(f);
        else activeTags.add(f);
      }
      syncChips();
      apply();
    });
  });

  if (searchInput) {
    searchInput.addEventListener('input', () => {
      query = searchInput.value.trim().toLowerCase();
      apply();
    });
  }

  // Homepage themes link here as publications.html?area=<name>.
  const areaTags = { generalization: 'generalization', evaluation: 'measurement', society: 'applications' };
  const area = new URLSearchParams(window.location.search).get('area');
  if (Object.prototype.hasOwnProperty.call(areaTags, area)) {
    activeTags.add(areaTags[area]);
    syncChips();
    apply();
  }

})();
</script>
```
