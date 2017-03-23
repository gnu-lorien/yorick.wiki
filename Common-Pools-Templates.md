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

# Werewolf Form Bonuses with Initiative Calculation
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
<td>+1 bonus to Brawl (<%= bp + 1 %>), Melee (<%= mp + 1 %>), Firearms (<%= fp + 1 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>+3 bonus to Dodge (<%= dp + 3 %>)</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>) and Melee (<%= mp + 4 %>)</td>
<td>+4 bonus to Brawl (<%= bp + 4 %>)</td>
<td>Lupus-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td>Dexterity focus: Dodge (<%= dp + 5 %>) bonus becomes +5</td>
<td>Strength focus: Brawl (<%= bp + 6 %>) and Melee (<%= mp + 6 %>) bonus becomes +6</td>
<td>Stamina focus: 3 additional health levels</td>
<td>Initiative: (<%= init %>)</td>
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

# Ajaba Form Bonuses with Initiative Calculation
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
# Ananasi Form Bonuses with Initiative Calculation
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
# Bastet Forms Bonuses with Initiative Calculation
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

# Corax Form Bonuses with Initiative Calculation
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

# Gurahl Form Bonuses with Initiative Calculation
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

# Kitsune Form Bonuses with Initiative Calculation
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

# Ratkin form Bonuses with Initiative Calculation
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

# Rokea Form Bonuses and Initiative Calculation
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
<th>Long Fins</th>
<th>Round Back</th>
<th>Standing Jaws</th>
<th>Fighting Jaws</th>
<th>Swimming Jaws</th>
</tr>
<tr>
<td>None</td>
<td>Can use tools and all weapons</td>
<td>Aggravated damage with teeth and claws</td>
<td>Aggravated damage with teeth</td>
<td>Can bite without grappling</td>
</tr>
<tr>
<td>Homid-breed: can decrease Rage</td>
<td>+2 bonus to Brawl (<%= bp + 2 %>), Melee (<%= mp + 2 %>), and Firearms (<%= fp + 2 %>)</td>
<td>Can bite without grappling</td>
<td>Can bite without grappling</td>
<td>Can track using scent underwater</td>
</tr>
<tr>
<td>Initiative (<%= init %>)</td>
<td>Stamina focus: 3 additional health levels</td>
<td>+6 bonus to Brawl (<%= bp + 6 %>)</td>
<td>+6 bonus to Brawl (<%= bp + 6 %>)</td>
<td>Swim: can breathe underwater</td>
</tr>
<tr>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>+1 aggravated damage on bite attacks</td>
<td>+2 aggravated damage on bite attacks</td>
<td>Sending: can communicate to other Rokea up to a mile away while underwater</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Swim: can breathe underwater. Can breathe and function on land.</td>
<td>Swim: can breathe underwater</td>
<td>Squamus-breed: can decrease Rage</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Sending: can communicate to other Rokea up to a mile away while underwater</td>
<td>Sending: can communicate to other Rokea up to a mile away while underwater</td>
<td>Initiative (<%= init %>)</td>
</tr>
<tr>
<td></td>
<td></td>
<td>Strength focus: Damage on bite attacks rises to +2 points of damage</td>
<td>Strength focus: Damage on bite attacks rises to +3 points of damage</td>
<td></td>
</tr>
<tr><td></td>
<td></td>
<td>Initiative (<%= init %>)</td>
<td>Initiative (<%= init %>)</td>
<td></td>
</tr>
</table>
```

# Basic Renown and Staredown Mechanics
```
<style>
table,th,td {border: 1px solid black;border-collapse: collapse;font-size: 75%;}
</style>
<table style="width:100%">
<tr>
<th>Glory</th>
<th>Honor</th> 
<th>Wisdom</th>
<th>Staredown Challenge</th>
</tr>
<tr>
<td><b>Commanding Presence:</b> you can spend a trait of Glory
Renown to assume an air of command. For the next five
minutes, any Garou with fewer dots of Rank than you
who desires to contradict your orders must spend a trait
of Glory, spend a point of Willpower, or challenge you
through an accepted means</td>
<td><b>Sterling Reputation:</b> Spend a trait of Honor. For the next five minutes, Garou, Fera,
and kinfolk cannot challenge your statements as false
or dishonorable, unless they spend a trait of Honor
Renown or a point of Willpower to do so.</td>
<td><b>Auspicial Purview:</b> Should a situation arise 
that pertains to your auspice spend a trait of Wisdom.
For the next five minutes,
anyone not of your auspice who wishes to interfere
without your explicit instructions must either spend a
trait of Wisdom Renown or spend a point of Willpower
to do so. If she is unwilling to or cannot spend either, she
must immediately follow your instructions or withdraw
from the situation.</td>
<td rowspan="3">
<p><b>1.</b> To initiate a Staredown, lock eyes with your opponent.
You must have her Gaze and Focus to do so. If your opponent declines they lose the challenge.</p>
<p><b>2.</b> Form your Staredown Pool</p>
<ul><li>Physical+Animal Ken+Rank</li><li>Social+Leadership+Rank</li><li>Mental+Intimidation+Rank</li></ul>
<p><b>3.</b> Throw challenge using your chosen pool.</p>
<p><b>4.</b> Loser cannot challenge, attack, or aggress against the winner for the next 10 minutes. A Garou who fails to acknowledge a loss during a
Staredown is assigned the moniker Dishonorable.</p></td>
</tr>
<tr>
<td><b>Back Off:</b> Spend a trait of Glory and softly
growl. Any who wish to remain within one
step of you must either spend a point of Willpower or
immediately attack you. This lasts for five minutes.</td>
<td><b>Honored Introduction:</b> Spend a trait of Honor 
and announce your name, rank, and auspice.
A Garou or Fera must introduce themselves, 
stating plainly her name, rank, and 
auspice or spend a point of Willpower if
they wish to discourteously refuse.</td>
<td><b>For the Greater Good:</b> Spend a trait of Wisdom and 
offer an apology or a brief explanation.
You compel a spirit of Jaggling stature or
less to accept the necessity of your actions.
For the next 24 hours, you cannot earn the 
flaw Spirit Notoriety as a result of your 
dealings with this spirit. This does not 
necessarily earn the spirit's cooperation.</td>
</tr>
<tr>
<td><b>Unconquerable Spirit:</b> You can spend a trait of Glory
to retest a Staredown challenge. You may use this retest
before or after a Willpower retest, as you desire.</td>
<td><b>Master of Decorum:</b> Spending a trait of Honor and make
a sincere apology. For the next five minutes, 
any Garou or Fera who would otherwise
be openly hostile in the face of your apology must first
spend a point of Willpower to do so. Other Garou
view the use of Honor Renown in this way as suffcient
reparation for a minor slight. A momentary lapse in judgment must be
excused but grave insults or physical violence are not overlooked.</td>
<td><b>Wisdom of the Ancient Ways:</b> Spend a trait of
Wisdom to retest a rites challenge you conduct yourself,
or one in which you assist. You can use this retest before
or after a Willpower retest, as you see fit.</td>
</tr>
</table>
```
# Harano, Wyrm Taint, Curse Mechanics
```
<style>
table {
    border-collapse: collapse;
    table-layout: fixed;
    width: 100%;
}
th {
	font-size: 75%;
    border: 1px solid black;
    border-collapse: collapse;
    width: 45px;
}
th+th {
	font-size: 75%;
    width: auto;
}
td {
	border: 1px solid black;
    border-collapse: collapse;
    font-size: 75%;
    width: 45px;
}
td+td {
    font-size: 75%;
    width: auto;
}
</style>

<table style="width:100%">
  <tr>
    <th></th>
    <th>Harano</th>
    <th>Wyrm Taint</th> 
    <th>The Curse</th>
  </tr>
  <tr>
    <td><b>Stage 1</b></td>
    <td>You suffer from all of the
penalties of the Flaw: Careless.</td>
    <td>You feel unclean, as though there is something
wrong with your ﬂesh, and your soul feels heavy and
listless.</td>
    <td><b>Introduction:</b> When a human or wolf meets a Garou,
they immediately feel anxious in her presence. </td>
  </tr>
  <tr>
    <td><b>Stage 2</b></td>
    <td>When checking for anger frenzy,
you receive a +2 penalty to your current Rage level,
as though you have 2 additional points of Rage.</td>
    <td>You appear pale, ill, and clearly
uncomfortable in the presence of untainted servants
of Gaia. You now take twice as long to recover Gnosis as
you would normally.</td>
    <td><b>Five Minutes:</b> A human falls back on nervous
behaviors, such as avoiding eye contact or pulling on her
hair. Wolves raise their hackles, as they determine the
new wolf smells different, and begin to circle her.</td>
  </tr>
  <tr>
    <td><b>Stage 3</b></td>
    <td>When presented with a reminder of one
of the traumatic experiences that led you to Harano,
you suffer from the Derangement: Incapacitated:
Traumatic Event.</td>
    <td>You gain the derangement Destruction: Call of the Wyrm. Wyrm-affliated creatures sense your potentialand will naturally be friendly to you.</td>
    <td><b>30 Minutes:</b> Humans and wolves feel a
crushing sensation in their chests and fnd it hard to
catch their breath. </td>
  </tr>
  <tr>
    <td><b>Stage 4</b></td>
    <td>You cannot regain Willpower
until you have recovered from this stage of Harano.</td>
    <td>You must be located in a Wyrm affliated zone or in
the presence of a creature affliated with the Wyrm
to regain Gnosis. Werewolves without
Wyrm Taint gain a point of Wyrm Taint if they
are in your presence for longer than five minutes. You may choose two fomori taint powers.</td>
    <td><b>60 Minutes:</b> They become actively hostile in their social interactions and verbally antagonistic, especially if the Garou enters
what they consider to be their personal space.</td>
  </tr>
  <tr>
    <td><b>Stage 5</b></td>
    <td>You are unable to take any
action, even feeding yourself, unless forced by another.</td>
    <td>Your spirit has almost completely
surrendered to the Wyrm, and now your ﬂesh reﬂects this state. You can
exchange any tribal merits or gifts with any Black Spiral
Dancer merit or gift of the same cost or level while you
remain at the ffth stage of Wyrm Taint.</td>
    <td><b>90 Minutes:</b> Humans undergo the symptoms of
Delirium, as all of their senses
become overwhelmed by intense fear. </td>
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