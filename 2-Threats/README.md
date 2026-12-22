# 2. What Can Go Wrong?

This question is at the heart of technology threat modeling, and our tools, such as attack trees, can be adopted to conflict.  In "[Transforming Tech with Diversity-friendly software](https://docs.google.com/presentation/d/1JB3bTbJvjEypKlPu1JKV20Oz9YlF5zRCl3vLIPdDTrA/edit#slide=id.g2073602466_0_140)" Jon Pincus presented an attack tree for harrassing a person.  This is a way of investigating the question of "what can go wrong."  His tree is:

![A threat tree for harrassment comprised of triggering, flooding and making them look bad](https://github.com/adamshostack/conflictmodeling/blob/master/images/Harrassment-attack-tree-by-Pincus.png)

My current model is that there's interpersonal attacks and attacks by
nations or other large groups, although nations use interpersonal
attacks, there are things, such as election interference, that are
uncommon in interpersonal conflict.

##  Unintented Platform Effects on User Behaviour
Unintended consecounces of platform structure and capabilities. The structure of an online/social platform has the ability to influnce the behaviour of it's users. An example of that is the echo chamber where users are only shown content which agrees to their sensibilities. This makes the users more susceptible to different attacks.

# Ways of thinking about the problem

There are a lot of ways of conceptualizing the threats in this space, and none are inherently better than others. This page currently includes:


1. Images
2. Text and words
3. Fake content (which is broader than mis-information)
4. Bullying
   1. Online hate, harassment and abuse
   2. Harassment of researchers
7. An actor-centric approach

A 2025 paper [Threat Me Right: A Human HARMS Threat Model for Technical Systems](https://arxiv.org/abs/2502.07116) presents a model of five elements: Harassment, Access and infiltration, Restrictions, Manipulation and tampering, and Surveillance. 

# Text threats
Text driven threats are now in their own [page](text.md)

# Images
Conflict over images seems to run eternal.  From Nazi flags to nipples, image content is a constant battlefield.  This list is to provoke thinking about the range of issues presented with images, not to suggest solutions.

A taxonomy of images
1. Clothing/lack thereof
     1. Full nudity with consent of the model
     2. breasts/breastfeeding/female-presenting breasts
     3. Lack of burqa or other covering
     4. Unclothed children
          a. In art (eg, Led Zeppelin Houses of the Holy album cover; Ruebens, The Holy Family with Saints Francis and Anne and the Infant Saint John the Baptist)
          b. In family photos
          c. Child abuse/child sexual abuse
2. Symbols
     1. Swastikas (banned in Germany, offensive in other places, sacred to Hindus)
     2. Controversial (eg, Confederate flags)
     3. Other political symbols either banned or offensive, and also meaningful
     4. Consider appropriated symbols such as Pepe the Frog?  (Pepe was adoped as a symbol of the alt-right. When do you ban him? Note that https://en.wikipedia.org/wiki/Pepe_the_Frog shows that Apple has banned it, Google has not.)
3. Behavior/action
    1. Murder videos
    2. incitement to criminal acts/terror
    3. Pornography (filmed/photographed with the consent of adult models, surreptitious/revenge, children/unwilling participants)
4. Representations
    1. Racial stereotypes
    2. Religious stereotypes
    3. Religious text (Doormat with verses from the Koran) See [Modan19](https://www.cair.com/good_news_alert_cair_welcomes_amazon_s_removal_of_doormats_bath_mats_with_islamic_religious_text)
    3. Representations of people (the prophet Mohammed)
5. Legal issues
     1. Copyright violations
     2. Lese-Majeste






# Fake content
    1. Fake Identities - used to conceal / spoof identities
    2. Fake Audiences - used to fake level of support and social validation
    3. False Facts - Confident assertion of false information
    4. False Narratives - the use of false information and arguments to influnce public/user opinion.
   


# By topic area
     1. Interpersonal attacks
     2. Attacks by nation states
     
Attacks: 
     * race
     * religion
     * sex &/or gender
     * threats
     * politics
     * trolling
     * revenge
     * harrassment
     * libel.
Attacks outside the US might also include lesse-Majeste, blasphemy, or political advocacy.

# Bullying

There's quite a lot on cyber-bullying and it would be helpful to have a catalog or at least pointers

## Online Hate, Harrassment and Abuse
An academic [Systemization of Knowledge paper](https://zakird.com/papers/abuse_sok.pdf) at IEEE Security & Privacy 2021 synthesized a wide set of research on the topic and created a taxonomy of:

* Toxic content (including bullying, trolling, threats of violence, sexual harrassment, etc)
* Content leakage (including doxing, sextortion, outing, leaked chats, etc)
* Overloading (comment spam, dogpiling, ddos)
* False reporting (Swatting, false abuse reporting)
* Impersonation 
* Surveillance (stalking, account monitoring, device monitoring)
* Lockout and control

(The list above is a sampling.)

## Harassment of Researchers
An academic paper, [I'm a Professor, which isn't usually a dangerous job": Internet-Facilitated Harassment and its Impact on Researchers](https://arxiv.org/abs/2104.11145) presents a summary of vectors through which their interviewees had been subjected to attacks including:

* Academic (Censorship, Interference with career)
* Cyber attack (Account compromise, Doxxing of researcher or family)
* In-person (Demonstration, intimidation, verbal, weaponization of law enforcement)
* Media (blogs, news sites, television)
* Online Hate (4chan, email, facebook, twitter, youtube, zoom bombing)
* Phone calls 
* Reputational attacks (gotcha baiting, slander campaigns)
* Snail mail (objects, letters, packages)
* Threats (blackmail, physical violence)
 
This work differs from the hate, harassment and abuse work in that it is empirically derived from abuse experienced by participants, and those participants were all academics.

## Stubs to be expanded

### Fake news
There's work to mine by at least Kate Starbird and Craig Silverman.

### Using houses for parties ('Disruptive gatherings')
Airbnb's anti-party approach: [How Airbnb screens for potential disruptive gathering risk](https://www.airbnb.ca/help/article/3280) and [Airbnb launches 'elevated' anti-party tech; hundreds of B.C. parties deterred last year](https://dailyhive.com/vancouver/airbnb-bc-vancouver-parties) "[Airbnb uses] automated processes to look for signals that suggest the booking may present a higher risk for a potential disruptive gathering. These signals may include, but are not limited to, data related to a guest's reservation, guest's account history, the listing itself, and message thread topics."

### Elections 
At Facebook's F8 Conference in 2018, Alex Stamos presented a taxomony:  

* Attacks on knowledge including amplification of fake messages
* Safety of elections: harrassment, account takeover, threats of violence against voters, candidates, election officials
* attempts to disenfranchise/reduce turnout
* attempts to confuse votres to vote for a different candidate


