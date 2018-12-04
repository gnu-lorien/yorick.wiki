* [Players](#players)
    * [How can I add a second Haven?](#how-can-i-add-a-second-haven)
    * [Can you add more validation and rules from the book?](#can-you-add-more-validation-and-rules-from-the-book)
    * [I was a little confused by the ability to add a "Specialize Name" under skills vs the option on the main screen for "Lore specializations" for example. Are they the same or different?](#i-was-a-little-confused-by-the-ability-to-add-a-specialize-name-under-skills-vs-the-option-on-the-main-screen-for-lore-specializations-for-example-are-they-the-same-or-different)
    * [My XP totals don't match the ones I calculated on a piece of paper. What gives?](#my-xp-totals-dont-match-the-ones-i-calculated-on-a-piece-of-paper-what-gives)
    * [I'm playing a Pander. Why is that clan not listed?](#i-m-playing-a-pander-why-is-that-clan-not-listed)
    * [Auspicious Merit](#auspicious-merit)
    * [Vestiges of Greatness](#vestiges-of-greatness)
    * [Caitiff and variable in-clan disciplines?](#caitiff-and-variable-in-clan-disciplines)
    * [Paths of Enlightenment](#paths-of-enlightenment)
    * [Magical Expertise Merits (Thaumaturgical Expertise and Necromantic Expertise)](#magical-expertise-merits-thaumaturgical-expertise-and-necromantic-expertise)
    * [I'm having trouble getting Yorick to load, what do I do?](#i-m-having-trouble-getting-Yorick-to-load-what-do-I-do)
* [Storytellers](#storytellers)
    * [How do I create my Troupe?](#how-do-i-create-my-troupe)
    * [Should my ST account need to be separate from my player account?](#should-my-st-account-need-to-be-separate-from-my-player-account)
    * [How do I make named NPCs?](#how-do-i-make-named-npcs)
* [Administrators](#administrators)

# Players
## How can I add a second Haven?
Yorick only natively supports one dedicated specialization list; however, you can use Specialize Name to specialize any background. Go into the first haven you buy, in the lower field write in a specialize name, either the name of the haven or just put 1. That makes it unique and you are able to pick haven again, do the same thing for 2.

## Can you add more validation and rules from the book?
There are a series of feature requests that I've been labelling "Rules Enforcement." Most of these I'm avoiding implementing because we don't have any sort of license from the copyright holders. I want to avoid as many mechanics as I can while still making the tool useful. In particular, I am avoiding these two things:

1. Being able to use this tool without having access to a copy of the book
2. Emulating elements of the Settings described in the book

The first is to avoid copyright issues.

The second is for similar reasons, but also because these elements are the most flexible. For example, the names of factions within the Camarilla is specified in the book, but those sections are also intended to be changed by local storytellers. Adding a bunch of rules that masks these things makes that harder for storytellers running odd combinations and other things I didn't foresee. 

## I was a little confused by the ability to add a "Specialize Name" under skills vs the option on the main screen for "Lore specializations" for example. Are they the same or different?

Different.

Specialize Name is used for individual entries that have extra names associated with them where the value of that specialization takes the dot value. For example, when you specialize performance, you purchase the trait multiple times for each type of Performance to reflect each individual skill.

In contrast, Lores are a global rating with individual specializations that give you availability. Therefor they have a list of names associated with one dot rating.


## My XP totals don't match the ones I calculated on a piece of paper. What gives?

If you go to the character's log (not the experience history) it'll show exactly what the server thought it was doing at each step. Most of the time when people think that their total is off it's because of one of these reasons:

* They hadn't set their gen correctly when they started buying stuff
* The difference between the way Yorick represents flaws (negative points) and the way people tend to do it on sheets (additional XP). Yorick represents Flaws this way so as to not confuse the XP starting and acquired per month totals.
* Removing Merits refunds the points by default, rather than paying the double XP cost as people expect. This is because the server stores the value of the sheet, not the accumulated total over time.

## I'm playing a Pander. Why is that clan not listed?

BNS is divided between base mechanics and setting. Pander is technically a social distinction in the Sabbat setting. Pick Caitiff as your clan and just punch (in-character) anybody that calls you by the wrong name.

## Auspicious Merit

It may seem counter-intuitive, but in order to take this merit properly your character must be temporarily out of compliance. Despite what it implies, you can trick the character creation mode into letting you take essentially whatever amount of merit points you want. It's up to you and your storyteller to resolve this correctly by the rules of your setting.

Take Auspicious as the Merit during character creation. As your last merit, take whichever merit it is that you're using Auspicious to pay for. When you're done with character creation, go to the Merits section of your sheet. Click on Auspicious, then change the Specialize Name to match the name of the Merit that you purchased. Save your changes. Then click on the Merit that you reduced the cost of. Set the free value to match the value of the Merit. Save your changes.

This will refund you the cost of the Merit and show a pointer on Auspicious to what you bought.

## Vestiges of Greatness

When you're done with character creation, go to the Merits section of your sheet. Click on Vestiges of Greatness, then change the Specialize Name to match the name of the Discipline you've picked as your new in-clan discipline. Save your changes and go back to the main page.

Select "Extra in clan disciplines." Add all of the disciplines for your character to this list at rating 1. Now the costs should be calculated correctly going forward.

## Caitiff and variable in-clan disciplines?

Caitiff have no default in-clan disciplines, so you have to select them. At the main page for your character, click on "Extra in clan disciplines." Add all of the disciplines for your character to this list at rating 1. Now the costs should be calculated correctly when purchasing those disciplines in the Disciplines section of your sheet.

## Paths of Enlightenment

Go ahead and purchase the Merit for them while still doing character creation, but you'll have to do modifications afterwards no matter what.

Go to the main page and select Merits. Find the Merit for your Path of Enlightenment, and change the value to match whatever your setting document says the value should actually be.

Go to the main page and select Paths of Enlightenment/Humanity. Click on Humanity and Remove it. Add a new Path that matches what you want. Set your Path to the starting value (usually 4), and set the free value to match. Save your changes.

## Magical Expertise Merits (Thaumaturgical Expertise and Necromantic Expertise)

In order to take a merit with the same name multiple times you have to specialize it. I suggest adding the merits individually, then setting a specialize name, then adding another.

In settings where these merits only cost 1 xp, your storytellers may also allow you to simply take them once and then increase the value for each path you're going to add. For the purpose of cost calculations this is identical.

Adding these merits does not automatically add them to your additional in-clans list. At the main page for your character, click on "Extra in clan disciplines." Add all of the disciplines for your character to this list at rating 1. Now the costs should be calculated correctly going forward when you add them in the Disciplines page for your character.


## I'm having trouble getting Yorick to load, what do I do?  

Start by erasing your browser history & cookies. This should force a logout so you can log back in. If this doesn't work it may be because you are running a third party app such as Ublock or Adblocker. These apps can block Yorick from loading properly. Just turn them off & Yorick should work fine. depending on the app you are running you may be able to "white list" Yorick; this should solve the problem permanently.  

# Storytellers
## How do I create my Troupe?
Currently an administrator has to do it for you. Contact the admins with your troupe information and they'll try to get things set up for you.

## Should my ST account need to be separate from my player account?

Nope. Just make one account that matches to your name, not to any particular role in a troupe. Some people have multiple roles and different troupes and you use the same account for all of those.

## How do I make named NPCs?

You make NPCs the same way as normal characters except that you set their Antecedence to NPC rather than Primary or Secondary. Make sure to have them join the chronicle so your other STs can see them.

# Administrators