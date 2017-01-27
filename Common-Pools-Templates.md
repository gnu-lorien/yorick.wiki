# Werewolf Forms

```text
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>
<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var firearms = _.find(character.get("skills"), "attributes.name", "Firearms"); %>
<% firearms = firearms ? firearms.get("value") : 0 %>
<% var fp = _.parseInt(physical) + _.parseInt(firearms) %>
<% var wits_focus = _.find(character.get("focus_mentals"), "attributes.name", "Wits"); %>
<% if (wits_focus) { %>
<%   var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<%   mental = mental ? mental.get("value") : 0; %>
<%   var mental_fp = _.parseInt(mental) + _.parseInt(firearms); %>
<%   if (mental_fp > fp) { %>
<%     fp = mental_fp; %>
<%   } %>
<% } %>

<table>
  <tr>
    <th>Homid</th>
    <th>Glabro</th>
    <th>Crinos</th>
    <th>Hispo</th>
    <th>Lupus</th>
  </tr>
  <tr>
    <td>None</td>
    <td>Aggravated damage with claws</td>
    <td>Aggravated damage with teeth and claws</td>
    <td>Aggravated damage with teeth and claws</td>
    <td>Can track using scent</td>
  </tr>
  <tr>
    <td>Homid-breed: can decrease Rage</td>
    <td>+1 bonus to Brawl (<%= bp %>,<%= bp + 1 %>), Melee (<%= mp %>,<%= mp + 1 %>), Firearms (<%= fp %>,<%= fp + 1 %>)</td>
    <td>Can bite without grappling</td>
    <td>Can bite without grappling</td>
    <td>Can bite without grappling</td>
  </tr>
  <tr>
    <td></td>
    <td>+3 bonus to Dodge (<%= dp %>,<%= dp + 3 %>)</td>
    <td>+4 bonus to Brawl (<%= bp %>,<%= bp + 4 %>) and Melee (<%= mp %>,<%= mp + 4 %>)</td>
    <td>+4 bonus to Brawl (<%= bp %>,<%= bp + 4 %>)</td>
    <td>Lupus-breed: can decrease Rage</td>
  </tr>
  <tr>
    <td></td>
    <td>Dexterity focus: Dodge (<%= dp %>,<%= dp + 5 %>) bonus becomes +5</td>
    <td>Strength focus: Brawl (<%= bp %>,<%= bp + 6 %>) and Melee (<%= mp %>,<%= mp + 6 %>) bonus becomes +6</td>
    <td>Stamina focus: 3 additional health levels</td>
    <td></td>
  </tr>
</table>
```

# Vampire Common Pools
```
<% var get_skill = function(n) { %>
<%   var s = _.find(character.get("skills"), "attributes.name", n); %>
<%   s = s ? s.get("value") : 0; %>
<%  return s; %>
<% } %>
<% var get_attribute = function(n) { %>
<%   var s = _.find(character.get("attributes"), "attributes.name", n); %>
<%   s = s ? s.get("value") : 0; %>
<%  return s; %>
<% } %>
<% var leadership = get_skill("Leadership"); %>
<% var intimidation = get_skill("Intimidation"); %>
<% var physical = get_attribute("Physical"); %>
<% var mental = get_attribute("Mental"); %>
<% var social = get_attribute("Social"); %>
<% var dodge = get_skill("Dodge"); %>
<% var brawl = get_skill("Brawl"); %>
<% var melee = get_skill("Melee"); %>
<% var investigation = get_skill("Investigation"); %>
<% var stealth = get_skill("Stealth"); %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var firearms = get_skill("Firearms"); %>
<% var fp = _.parseInt(physical) + _.parseInt(firearms) %>

<% var wits_focus = _.find(character.get("focus_mentals"), "attributes.name", "Wits"); %>

<% if (wits_focus) { %>
<%   var mental_fp = _.parseInt(mental) + _.parseInt(firearms); %>
<%   if (mental_fp > fp) { %>
<%     fp = mental_fp; %>
<%   } %>
<% } %>

Brawl: <%= bp %><br/>
Melee: <%= mp %><br/>
Dodge: <%= dp %><br/>
Firearms: <%= fp %><br/>
Presence: <%= social + leadership %><br/>
Dominate: <%= mental + intimidation %><br/>
Auspex: <%= mental + investigation %><br/>
Obfuscate: <%= mental + stealth %> | <%= mental %> + Wil
```