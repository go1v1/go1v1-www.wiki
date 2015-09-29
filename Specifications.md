**go1v1.me** is about dueling someone who dare facing you!
Choose the rules, play the match, and see the results.

## Features

- [Registration](#registration)
- [Duel someone](#duel-someone)
- [Profile](#profile)
- [Duels history](#duels-history)
- [Pending duels](#pending-duels)

## Registration

This is a 2 steps registration.
First the player signs up on **go1v1.me**, then he has to bind his summoner name with his account. This step also serves as account validation.

### Sign up

This classic step asks the player to provide a desired `login` and `password`. The `login` must be a valid email. There is no restrictions on the `password`.

### Pairing

In order to fetch data from Riot and ensure basic authentication, the player needs to provide his summoner name and proves that he owns it.

The process is as follows:

- The player opens **LoL**.
- He creates or renames one of his rune pages to a generated token. This token has a short life time.
- He specifies his summoner name in the app.
- He starts the binding process.

The backend will fetch rune pages for the specified summoner and check that one exists with the name being set to the token.

Once the process is completed the player is redirected to his [profile page].

For more details, see [Pairing Flow](../Pairing Flow).

## Duel someone

The creator of a duel specifies either a summoner name or an email of the target player and [match rules]. Multiple use cases can happen, here is a matrix illustrating them:

              | Registered        | Not registered
 ------------ | ----------------- | --------------
Summoner name | Duel notification | Ask for an email instead
Email         | Duel notification | Duel email

A **duel notification** sends a [Web notifications], a *duel email* and adds an entry to both players [pending duels] section.

A **duel email** regroups all informations about the duel with call to actions to accept or deny it. If the target player is not registered, the player will be first redirected to a [sign up] form.

If a summoner name was specified and the target player is not registered, an email will be asked instead.

### Rules

The creator specifies a set of rules that decide how a duel is won.
Those rules can be combined with each others with `and`/`or` relations.

Each rule can be:

- set as `towin` (necessary to win) or `tolose` (eliminatory)
- set for **both** or **each** player
- randomized by the app

Here are all available rules:

Rule        | Type     | Values
------------|----------|----------
Kill/death  | `number` | `0-10`
CS          | `number` | `0-300`
Turret      | `number` | `0-4`

### Restrictions

Restrictions can also be specified in order to add complexity to the duel.
Those restrictions can be combined with each others with `and`/`or` relations.

Each restriction can be:
- set as `required` or `forbidden`
- set for **both** or **each** player
- randomized by the app

Here are all available restrictions:

Restriction | Type     | Values
------------|----------|----------
Item        | `list`   | `enum`
Time        | `number` | `0-1800`
Damage      | `enum`   | `ad | ap | mixed`
Role        | `enum`   | `top | mid | jungle | adc | support`
Champion    | `list`   | `enum`

### Modes

To ease the creation of duels, presets of rules/restrictions already exist, they are called modes. The player can also create and share custom modes.

Here are all default modes:

TODO: complete this list.

- Classic: **3 kills** or **100 cs** or **1 turret**
- First blood: **1 kill**
- Time for a true display of skill: **1 kill**, **no health/mana potions**
- Your skills are inferior!: **3 kills for creator**, **1 kill for target**.
- Metal is harder than flesh: **classic**, **ad damages type**
- No zonhyas
- No ignite
- No flash
- Random

## Profile

It displays account informations, the 10 last duels completed and the 5 last pending duels.

Account information can be in place edited.

At the bottom of both lists there is a **view more** button that redirect to each list detail page. If lists are empty, a big call to action button is present to invite to duel someone.

## Duels history

It displays an infinite list of past duels, each duel being briefly summarized. When the user clicks on a duel, details are shown.

### Duel summary

It displays the basic informations of a duel:

- Status: **won** or **lost**
- Versus with both hereoes visuals
- Relative date of resolution
- Duel mode
- Relevent score (see details below)

#### Relevent score

The releent score will display the score related to the rule that ended the duel.
For example, if **3 kills/deaths** was set, and one of the players has killed 3 times, the score will display the number of kill death of each player. If **1 turret** was set, the score will display the number of turrets destroyed.

In case there are multiple rules defined, the decisive one will be displayed. For example if **3 kills/deaths** or **1 turret** destroyed were set and one of the player destroyed a turret and then killed 3 times, the score will display the number of turret destroyed.

### Details

It will display more informations about a duel: **all rules score** and **stuff**.
Active rules score will be visually emphasized, the decisive one will be the most emphasized.

## Pending duels

It displays an infinite list of duels that the player created/received and that are not resolved yet.

### Accept a duel

TODO
