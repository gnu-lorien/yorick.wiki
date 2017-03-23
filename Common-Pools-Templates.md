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

# Ajaba Form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var intimidation= _.find(character.get("skills"), "attributes.name", "Intimidation"); %>
<% intimidation = intimidation ? intimidation.get("value") : 0 %>
<% var ip = _.parseInt(social) + _.parseInt(intimidation) %>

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
<th>Anthros</th>
<th>Crinos</th>
<th>Crocas</th>
<th>Hyaenid</th>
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
<td>+3 bonus to Brawl (<%= bp + 3 %>), Melee (<%= mp + 3 %>), Firearms (<%= fp + 3 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>+2 bonus to Athletics (<%= ap + 2 %>), Intimidation (<%= ip + 2 %>)</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>), Melee (<%= mp + 4 %>), and +1 to damage on bite attacks</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>), gains the Hardened and Impact Absorption qualities</td>
<td>Hyaenid-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td>Strength focus: Brawl (<%= bp + 5 %>) bonus becomes +5</td>
<td>Strength focus: Brawl (<%= bp + 6 %>) and Melee (<%= mp + 6 %>) bonus becomes +6</td>
<td>Stamina focus: 3 additional health levels</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```
# Ananasi Form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var intimidation= _.find(character.get("skills"), "attributes.name", "Intimidation"); %>
<% intimidation = intimidation ? intimidation.get("value") : 0 %>
<% var ip = _.parseInt(social) + _.parseInt(intimidation) %>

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
<th>Araneid</th>
<th>Lilian</th>
<th>Pithus</th>
<th>Crawlerling</th>
</tr>
<tr>
<td>None</td>
<td>+2 bonus to Brawl (<%= bp + 2 %>), Athletics (<%= ap + 2 %>), Dodge (<%= dp + 2 %>), Intimidation (<%= ip + 2 %>)</td>
<td>Aggravated damage with claws</td>
<td>Aggravated damage with fangs and claws</td>
<td>Can squeeze through small cracks</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>Dexterity focus: Athletics (<%= ap + 4 %>), Dodge (<%= dp + 4 %>) bonus becomes +4</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>) and Athletics (<%= ap + 4 %>)</td>
<td>Can bite without grappling</td>
<td>Cannot initiate opposed challenges against characters</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>+2 bonus to Brawl (<%= bp + 2 %>), +1 bonus to Dodge (<%= dp + 1 %>)</td>
<td>All damage from incoming attacks is reduced to 1 point of damage.</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Strength focus: Brawl (<%= bp + 6 %>) and Athletics (<%= ap + 6 %>) bonus becomes +6</td>
<td>Can climb vertical surfaces at normal speed</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Stamina focus: 3 additional health levels</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```
# Bastet Forms Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var intimidation= _.find(character.get("skills"), "attributes.name", "Intimidation"); %>
<% intimidation = intimidation ? intimidation.get("value") : 0 %>
<% var ip = _.parseInt(social) + _.parseInt(intimidation) %>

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
<th>Sokto</th>
<th>Crinos</th>
<th>Chatro</th>
<th>Feline</th>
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
<td>+3 bonus to Dodge (<%= dp + 3 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>Dexterity focus: Dodge (<%= dp + 5 %>) bonus becomes +5</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>) and Melee (<%= mp + 4 %>)</td>
<td>+2 bonus to Brawl (<%= bp + 2 %>) and Dodge (<%= dp + 2 %>)</td>
<td>Feline-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Strength focus: Brawl (<%= bp + 6 %>) and Melee (<%= mp + 6 %>) bonus becomes +6</td>
<td>Stamina focus: 3 additional health levels</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```

# Corax Form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var intimidation= _.find(character.get("skills"), "attributes.name", "Intimidation"); %>
<% intimidation = intimidation ? intimidation.get("value") : 0 %>
<% var ip = _.parseInt(social) + _.parseInt(intimidation) %>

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
<th>Harpyia</th>
<th>Rara Avus</th>
<th>Corvus Magnus</th>
<th>Corvid</th>
</tr>
<tr>
<td>None</td>
<td>Aggravated damage with claws</td>
<td>Aggravated damage with beak and claws</td>
<td>Aggravated damage with beak and claws</td>
<td>Can peck without grappling</td>
</tr>
<tr>
<td>Homid-breed: can decrease Rage</td>
<td>+1 bonus to Brawl (<%= bp + 1 %>), Melee (<%= mp + 1 %>), Firearms (<%= fp + 1 %>)</td>
<td>Can peck without grappling</td>
<td>Can peck without grappling</td>
<td>+2 bonus to Athletics (<%= ap + 2 %>), Dodge (<%= dp + 2 %>), Stealth (<%= sp + 2 %>)</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>+3 bonus to Brawl (<%= bp + 3 %>), Dodge (<%= dp + 3 %>)</td>
<td>+2 bonus to Brawl (<%= bp + 2 %>), Dodge (<%= dp + 2 %>)</td>
<td>Flight: May take triple steps for each action spent on movement; can move in any direction</td>
</tr>
<tr>
<td></td>
<td>May take double steps for each action spent on movement</td>
<td>Flight: may take 6 steps in any direction for each action spent on movement</td>
<td>Flight: May take double steps for each action spent on movement; can move in any direction</td>
<td>(Corvid -breed: can decrease Rage)</td>
</tr>
<tr>
<td></td>
<td>Dexterity focus: Dodge (<%= dp + 3 %>) bonus becomes +3</td>
<td>Dexterity focus: Brawl (<%= bp + 4 %>) and Dodge (<%= dp + 4 %>) bonus becomes +4</td>
<td>Stamina focus: 3 additional health levels</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```

# Gurahl Form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var intimidation= _.find(character.get("skills"), "attributes.name", "Intimidation"); %>
<% intimidation = intimidation ? intimidation.get("value") : 0 %>
<% var ip = _.parseInt(social) + _.parseInt(intimidation) %>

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
<th>Arthren</th>
<th>Crinos</th>
<th>Bjornon, the Cave Bear</th>
<th>Ursus</th>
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
<td>+3 bonus to Brawl (<%= bp + 3 %>), Melee (<%= mp + 3 %>), and Firearms (<%= fp + 3 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>+5 bonus to Brawl (<%= bp + 5 %>) and Melee (<%= mp + 5 %>)</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>)</td>
<td>+2 bonus to Athletics (<%= ap + 2 %>) and Brawl (<%= bp + 2 %>)</td>
</tr>
<tr>
<td></td>
<td>Strength focus: Brawl (<%= bp + 5 %>) bonus becomes +5</td>
<td>+1 damage on Brawl and Melee attacks</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>Ursine-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Strength focus: Brawl (<%= bp + 7 %>) and Melee (<%= mp + 7 %>) bonus becomes +7</td>
<td> +1 damage on Brawl and Melee attacks</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Stamina focus: 3 additional health levels</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```

# Kitsune Form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var investigation = _.find(character.get("skills"), "attributes.name", "Investigation"); %>
<% investigation = investigation ? investigation.get("value") : 0 %>
<% var ip = _.parseInt(mental) + _.parseInt(investigation) %>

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
<th>Sambuhenge</th>
<th>Koto</th>
<th>Juko</th>
<th>Kyubi</th>
</tr>
<tr>
<td>None</td>
<td>+1 bonus to Athletics (<%= ap + 1 %>), Brawl (<%= bp + 1 %>), Melee (<%= mp + 1 %>), and Firearms (<%= fp + 1 %>)</td>
<td>Aggravated damage with teeth</td>
<td>Aggravated damage with teeth and claws</td>
<td>Can track using scent</td>
</tr>
<tr>
<td>Homid-breed: can decrease Rage</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>Gains Appearance social focus</td>
<td>+2 bonus to Athletics (<%= ap + 2 %>), Brawl (<%= bp + 2 %>), Firearms (<%= fp + 2 %>), and Melee (<%= mp + 2 %>)</td>
<td>+3 bonus to Brawl (<%= bp + 3 %>)</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>) and Investigation (<%= ip + 2 %>)</td>
</tr>
<tr>
<td></td>
<td>May gain additional tail</td>
<td>+3 bonus to Dodge (<%= dp + 3 %>)</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>Roko-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td>Dexterity focus: +2 bonus to Stealth (<%= sp + 2 %>)</td>
<td>+1 damage on bite attacks</td>
<td>May gain additional tail</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Can use tools and all weapons. May gain additional tail</td>
<td>Stamina focus: 3 additional health levels</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>Stamina focus: 3 additional health levels</td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
<tr>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td></td>
<td></td>
</tr>
</table>
```

# Ratkin form Bonuses
```
<% var physical = _.find(character.get("attributes"), "attributes.name", "Physical"); %>
<% physical = physical ? physical.get("value") : 0 %>

<% var mental = _.find(character.get("attributes"), "attributes.name", "Mental"); %>
<% mental = mental ? mental.get("value") : 0 %>

<% var social = _.find(character.get("attributes"), "attributes.name", "Social"); %>
<% social = social ? social.get("value") : 0 %>

<% var init = physical %>
<% if (mental > physical) {init = mental} %>

<% var brawl = _.find(character.get("skills"), "attributes.name", "Brawl"); %>
<% brawl = brawl ? brawl.get("value") : 0 %>
<% var bp = _.parseInt(physical) + _.parseInt(brawl) %>

<% var melee = _.find(character.get("skills"), "attributes.name", "Melee"); %>
<% melee = melee ? melee.get("value") : 0 %>
<% var mp = _.parseInt(physical) + _.parseInt(melee) %>

<% var dodge = _.find(character.get("skills"), "attributes.name", "Dodge"); %>
<% dodge = dodge ? dodge.get("value") : 0 %>
<% var dp = _.parseInt(physical) + _.parseInt(dodge) %>

<% var stealth = _.find(character.get("skills"), "attributes.name", "Stealth"); %>
<% stealth = stealth ? stealth.get("value") : 0 %>
<% var sp = _.parseInt(physical) + _.parseInt(stealth) %>

<% var athletics= _.find(character.get("skills"), "attributes.name", "Athletics"); %>
<% athletics = athletics ? athletics.get("value") : 0 %>
<% var ap = _.parseInt(physical) + _.parseInt(athletics) %>

<% var investigation = _.find(character.get("skills"), "attributes.name", "Investigation"); %>
<% investigation = investigation ? investigation.get("value") : 0 %>
<% var ip = _.parseInt(mental) + _.parseInt(investigation) %>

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
<th>Gigas Rodens</th>
<th>Rodens</th>
</tr>
<tr>
<td>None</td>
<td>+1 bonus to Athletics (<%= ap + 1 %>), Brawl (<%= bp + 1 %>), Melee (<%= mp + 1 %>), and Firearms (<%= fp + 1 %>)</td>
<td>Aggravated damage with teeth</td>
<td>Aggravated damage with teeth and claws</td>
<td>Can track using scent</td>
</tr>
<tr>
<td>Homid-breed: can decrease Rage</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>Dexterity focus: +2 bonus to Stealth (<%= sp + 2 %>)</td>
<td>+4 bonus to Athletics (<%= ap + 4 %>) and Dodge (<%= dp + 4 %>)</td>
<td>+3 bonus to Brawl (<%= bp + 3 %>)</td>
<td>+2 bonus to Investigation (<%= ip + 2 %>) and Stealth (<%= sp + 2 %>)</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>+2 bonus on Brawl (<%= bp + 2 %>) and Melee (<%= mp + 2 %>) attacks</td>
<td>+2 bonus to Dodge (<%= dp + 2 %>)</td>
<td>Can climb without movement penalty, carrying twice their weight</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Can use tools and all weapons</td>
<td>Stamina focus: 3 additional health levels</td>
<td>Loses half Physical Attribute, rounded up</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Dexterity focus: Athletics (<%= ap + 6 %>) and Dodge (<%= dp + 6 %>) bonus becomes +6</td>
<td>Initiative (<%= init %>)</td>
<td>Rodens-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td></td>
<td>Initiative (<%= init %>)</td>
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