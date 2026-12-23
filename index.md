---
layout: default
---

<div class="hero">
  <div>
    <h1>{{ site.title }}</h1>
    <p>I am a PhD student in <a href="https://dottorato-mds.campusnet.unito.it/">Modeling and Data Science</a> at the <a href="https://www.dipmatematica.unito.it/">Department of Mathematics “G. Peano”</a>, <a href="https://www.unito.it">University of Turin</a>, under the supervision of Prof. <a href="https://www.mathphysturin.unito.it/people/ruggiero">Matteo Luca Ruggiero</a>.</p>
    <p>My research focuses on relativistic positioning systems, combining analytical methods with numerical simulations.</p>
    <div class="contacts">
      <a href="#" onclick="location.href = 'mai' + 'lto:' + 'enrico.bellino' + '@' + 'unito.it'; return false;"><i class="fa-solid fa-envelope"></i> enrico (dot) bellino (at) unito (dot) it</a>
      <a href="https://orcid.org/0009-0004-5813-8106"><i class="fa-brands fa-orcid"></i></a>
    </div>
  </div>
  <img src="{{ '/assets/img/photo.jpg' | relative_url }}" alt="Portrait of {{ site.title }}">
</div>


<h2>News</h2>

{% for post in site.posts %}
<div class="entry">
<span class="when">{{ post.date | date: "%-d %b %Y" }}</span>
<div>
<h3>{{ post.title }}</h3>
{{ post.content }}
</div>
</div>
{% endfor %}
