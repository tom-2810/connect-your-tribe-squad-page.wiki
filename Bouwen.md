# 🙃 Avatar

Met een for each loop kan ik meerdere members ophalen en in een template plaatsen. Hierdoor hoef ik maar één keer de html structuur te maken en verder aanvullen met opgehaalde data. Als een member bepaalde data niet heeft zoals een profiel foto of website link vang ik dit af.

```html
<div class="profile-image">
   <% if (member.avatar) { %>
      <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" loading="lazy" onerror="this.src='/images/placeholder-avatar.jpg'"/>
      <% } else { %>
              <img src="/images/placeholder-avatar.jpg" alt="placeholder avatar" loading="lazy"/>
              <% } %>
</div>
```

# 🔗 Linkjes

En voor de GitHub link controleer ik of de opgehaalde link begint met `https://github.com/`. Zo ja? Dan is de link compleet en kan ik deze meteen plaatsen in de DOM. Zo niet, dan voeg ik dit nog even toe. Hier ga ik er dus wel van uit dat de member minimaal een GitHub name heeft opgegeven.

```html
<ul class="member-links">
   <% if (member.gitHubHandle) { %>
   <li class="github">
   <% if (new RegExp("/(https?:\/\/)?(github.com)\/").test(member.gitHubHandle)) {
   %>
      <a href="<%= member.gitHubHandle %>">
      <% }else{ %>
             <a href="https://github.com/<%= member.gitHubHandle %>">
             <% } %>
                   <img src="/images/svg/github.svg" alt="">
                    </a>
               </li>
                <% } %>

         <% if (member.website) { %>
         <li class="website"><a href="<%= member.website %>"><img
         src="/images/svg/website.svg" alt=""></a></li>
   <% } %>
</ul>
```

# 🫂 Squadpage navigatie

```html 
<ol class="squad-links">
            <li <% if (squad.name==='Squad A' ) { %> class="active-squad"<% } %> >
                    <a href="/?squad=squad-a-2022">Squad A</a>
            </li>
            <li <% if (squad.name==='Squad B' ) { %> class="active-squad"<% } %> >
                    <a href="/?squad=squad-b-2022">Squad B</a>
            </li>
            <li <% if (squad.name==='Squat C' ) { %> class="active-squad"<% } %> >
                    <a href="/?squad=squat-c-2022">Squat C</a>
            </li>
        </ol>
```

# 🔦 Sorteren

```html 
<div class="sorting">
            <span>Sorteren op: </span>
            <select id="sorter"
                onchange="document.location.href = '/?squad=<%= squad.slug %>&orderBy=name&' + this.value">
                <option value="direction=ASC">Naam A-Z</option>
                <option value="direction=DESC">Naam Z-A</option>
            </select>
</div>
```

```js
const sorter = document.querySelector('#sorter');
const direction = new URLSearchParams(window.location.search).get('direction');
    if (direction != null) {
        sorter.value = "direction=" + direction;
    }
```

