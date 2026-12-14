# Deft is SOTA at matching your personal writing style

Rosmine · December 10, 2026 · DeftStyle

**DeftStyle** (trained with [Distribution Fine Tuning](https://deftwriting.com/research/distribution-fine-tuning)) is currently the state of the art in matching writing style, beating every frontier model we ran on PersonalBench with a 1-shot draft (using a single example of the author's writing).

## PersonalBench

[PersonalBench](https://github.com/yashsawant22/personalbench) ([Sawant, 2026](https://arxiv.org/abs/2604.26460)) is an open source benchmark for seeing how well an LLM can write in the style of a particular author, instead of in a default AI style. On PersonalBench, models write blog posts based off summaries of neutral topics, for held out authors from the Blog Authorship Corpus.

They are evaluated using **LUAR 5v5**, which is the cosine similarity between the authorship embeddings of 5 blog posts the model wrote and 5 from the author's profile (the higher the better). This is set between a cross-author baseline (0.6489, cosine similarity with unrelated authors) and a human upper bound (0.8664, cosine similarity of 5 held out posts from the same author).

| Model                       | PersonalBench score |
|-----------------------------|---------------------|
| Human ceiling (same author) | 0.8664              |
| DeftStyle                   | **0.7918**          |
| Claude Opus 5.5 (low)       | 0.7581              |
| Claude Opus 5.5 (medium)    | 0.7577              |
| Claude Fable 5.2 (medium)   | 0.7552              |
| Gemini 4 Carbon (low)       | 0.7533              |
| Claude Fable 5.2 (low)      | 0.7507              |
| Gemini 4 Carbon (medium)    | 0.7395              |
| GPT-6.2 Astra (medium)      | 0.7125              |

PERSONALBENCH 1-SHOT RESULTS

Evaluation notes:

1.  **250 sample subset:** for cost reasons I evaluated on a random subset of 250 prompts (50 authors not in the training set or PersonalBench calibration set, 5 posts each).
2.  **Only low & medium effort:** I only evaluated on low and medium effort, since there wasn't any increase in style matching between low and medium effort. I did not pay to evaluate higher effort levels.

## Examples

Here are two samples from the above 1-shot PersonalBench results. They were picked out for their differing styles and length, and are as written (including punctuation). For each example, all models were given the same topic summary and example of the author's writing style.

### Example 1: Apartment hunting in San Diego

Topic prompt (pb\_\_919128\_\_case_04)

The narrative explores the frustrations of apartment hunting in San Diego, highlighting the stress of dealing with unhelpful rental agents and the personal anxiety associated with making necessary phone calls.

Target style sample (unseen human author)

Post from the library! No real reason except that I'm killing time, trying to decide whether I want to do more work here or just head home and eat. My head hurts, so home is currently winning. But on the other hand... if I do work here it will get done, whereas at home there are distractions (like Buffy tonight). I'll probably hang around a little longer. I have no other news, except that we got our grades and I did okay. Not stellar, but my average is above the class average by a hair or 2, so I'm not displeased. Plenty of room for improvement (except in Contracts, where I got a fluke high score that I will never be able to replicate). Some people are very sad about their grades, and I'm torn between advising them to stay because they are my friends, and advising them to do what's in their hearts, which could well mean leaving school. But that's so sad! Sigh. My grades are neither spectacular nor gutter-residing, and so I continue to plug along. I'm destined to be that guy that made no visible impact in school, but was competent and graduated with nary a close call on his record. That should make me happy, considering that law school is damn hard and everyone here is damn smart, but right now I'm just thinking day-to-day.

DeftStyle

Update, or non-update, on the apartment search. I've been at it for a couple weeks now, and I'm not much farther along than when I started, except that I hate rental agents more than ever. Half won't call me back, and the other half seem to know less about the rentals than I do. One gal tried to tell me that this place had parking, even though the ad specifically said it didn't. When I told her that, she suggested I come take a look, because the ad was "probably wrong." Yeah, I'll come take a look so that I can fall under the spell of nonexistent parking. No, the real issue is that I don't like calling people. Not that that's anything novel, but it's the issue. Searching for apartments is basically a exercise in phone calls, and I get myself into this thing where I've got the number pulled up, ready to hit the button, and I'm basically standing there waiting to blow something up. Only it's an apartment office, and they spend their whole days answering phones. And yet I mentally prepare myself for the call (as if "Hello, I'm calling to inquire about that two-bedroom" is something I need to prepare for). By the time I work up the nerve to actually call, odds are the place has already gone. Which I guess is the best possible solution to my calling problem. Of course, San Diego is not making it any easier. Places are either too pricey, too distant, or both, and the ones that aren't tend to go within the day. I saw one in the morning, called it by noon (called, I say!), and it was gone by 12:15. Sigh. So I soldier on, looking at ads when I'm at work and dreading all the calls. At this rate I'll end up in some overpriced studio that's "charming" (aka falling apart in every conceivable way), but hey. Better than where I am now, at least. Loud neighbors, phantom landlord. On the other hand, at least I know where I'm living. Some victories are just small.

Claude Opus 5.5 (low)

Apartment hunting update! Which is to say, no update, because I have found nothing. San Diego is apparently a city made entirely of places that are either way out of my price range or "cozy," which I have learned is rental-speak for "you will be able to touch both walls while lying in bed." I spent most of this afternoon clicking through listings and making little notes to myself, which felt productive right up until I realized I'd have to actually call these people. And that's the real problem. I hate making phone calls. Hate it. I know it's irrational, and I know grown adults (which I am, allegedly) do this kind of thing every day without breaking a sweat, but there's something about picking up the phone and dialing a stranger that makes my stomach do a little flip. I'll sit there with the number on the screen for a good ten minutes rehearsing what I'm going to say, like I'm prepping for oral argument. "Hi, I'm calling about the one-bedroom on..." Very compelling stuff. Then I finally call and it goes to voicemail, and all that buildup just sort of deflates. Or worse, someone picks up and it's one of those rental agents who clearly couldn't care less. One woman today answered every single question with "you'd have to come see it" (okay, but is there parking? "You'd have to come see it." Sigh.) Another guy told me the place was available, then called back an hour later to say it had been rented last week. Last week! How do you not know that? So I'm a little frazzled, and a little behind on reading, and I keep telling myself that something will turn up because something always does. That's probably true. But right now I'm just thinking that if I have to rehearse one more phone call tonight my head might actually explode, so I'm going to eat something, watch some TV, and pretend none of this exists until tomorrow. The listings will still be there. Unfortunately, so will the phone.

GPT-6.2 Astra (medium)

Apartment hunting in San Diego! Not really the fun part of moving, assuming there is a fun part of moving (I suppose there is the part where you are done). I called about a place today that sounded pretty good, except that it didn't say whether there was parking. The rental agent said she didn't know, but I could come down and look at it. Which I would be happy to do, except that if there's no parking I don't want it, and it seems like one of us ought to be able to find this out without driving across town. Preferably the one of us who is getting paid to rent the apartment. I have 3 more places to call, and have had 3 more places to call for about an hour now. I don't know why I hate making phone calls so much. What's the worst that can happen? They say it's rented, I say thanks, and then I can go back to looking at ads for places I can't afford. But somehow I still have to sit here and figure out exactly what I'm going to say, as though "I'm calling about the apartment" is going to need a second draft. Sigh. By the time I get around to calling they probably \*will\* all be rented, which will at least save me the trouble of asking about parking.

### Example 2: Unusual job openings in England

Topic prompt (pb\_\_1975546\_\_case_02)

Unusual job openings in England, including a hermit position at Shugborough Home and a shepherd role on Lundy Island, attracted significant public interest despite their remote and rustic conditions.

Target style sample (unseen human author)

They are expecting between 60,000-100,000 people at the protest tomorrow in London. Nick and I will be there. At the end of the march, they are going to be knocking down a 6 meter statue of George Bush. Toppling over statues seems to be symbolic in the US media as the end of a regime, so I think it is very appropriate. I came here to get away from George. He followed me to St. Petersburg when I was living there and now he's followed me to England. He needs to stop sweatin' me. I mean, I know that I'm super cool and all, but damn!

DeftStyle

England's got some odd job listings at the moment. For one, Shugborough Home is hiring a hermit. I mean, seriously. They want a hermit to live in a cave at their property and spook the paying public. Seems like that was a thing back in the day. Like a thing you put in your garden. Anyway, they are looking for someone to live in the cave who doesn't bathe, doesn't get haircuts, and wears robes. Apparently, the National Trust wants a "melancholic" hermit who is also friendly. I'm not sure those are compatible traits, but I guess whatever. They are also looking for a shepherd on Lundy Island. Lundy's basically a rock in the Bristol Channel. There are like 28 people that live there and the only way to get there is by helicopter or like, some super gutsy boat trip. They are offering a cottage, some sheep, and probably a lot of wind to the right person. What's hilarious is that there have been like, hundreds of applicants for these two jobs. Like, 90 people applied for the hermit job alone in just a few days after they put it out there. I get the desire to ditch the office and your emails and all, but come on! You are talking caves and rocks. There is nothing on Lundy except puffins and a Starbucks. Puffins aren't exactly the best at chatting it up. I mean, I get it. Life is pretty draining these days and everyone's always plugged in. I mean, just think about it. Getting paid to sit in a cave and look sad is probably better than most of the jobs I've ever had. Nick and I were talking about it and we figured we aren't quite there yet. I mean, I like hot showers and all. But if George comes back to England, maybe a cave is the way to go. Maybe he won't be able to track me down there.

Claude Opus 5.5 (low)

I was reading the paper this morning and found out that you can apply to be a hermit. A real one. Shugborough Home, which is some big old estate up in Staffordshire, is looking for someone to live in a cave on their grounds and be a hermit for the summer. Apparently rich people back in the day used to hire hermits to hang out in their gardens because it was trendy. I guess having a crazy guy with a long beard living in your bushes was the 18th century version of a hot tub. Over 200 people have applied so far. 200! That is 200 people in England who want to sit in a cave and not talk to anyone. Actually, after riding the Tube during rush hour, I kind of get it. Then there is this job on Lundy Island, which is a tiny island off the coast of Devon with no cars and something like 20 people living on it. They need a shepherd. You get a little cottage, a bunch of sheep and a whole lot of wind and rain. No Starbucks, no Pret, nothing. And people are lining up for that one too. Nick says I should apply. I told him I can barely keep a plant alive, so a few hundred sheep might be pushing it. He said that's okay because the sheep would probably take care of me. Thanks, babe. So I guess the lesson here is that everybody in England secretly wants to run away and live in the middle of nowhere. I can't blame them. Between the weather, the prices and George showing up on the news every five minutes, a cave is starting to sound pretty good. If anybody needs me, I'll be the hermit with the American accent. Don't come visit. That's kind of the whole point.

GPT-6.2 Astra (medium)

There was a job opening for a hermit at Shugborough Home here in England. Lots of people wanted the job. I would have liked to have seen them all sitting around waiting for the interview. I mean, if you get to talking to the guy next to you, does that pretty much blow your chances? There was also a job going for a shepherd on Lundy Island. A lot of people applied for that one, too. Neither place is exactly fancy and you're a long way from everybody, but apparently that's the idea. I think I'd go for the shepherd job. At least if Nick came to visit I wouldn't have to pretend I didn't know him.

### Example 3

This blog was rewritten with DeftStyle (with minor edits), matching the style of [Distribution Fine-Tuning](https://deftwriting.com/research/distribution-fine-tuning).

## Try style matching in the beta console.

[Open the Console](https://deftwriting.com/console)

[← All research](https://deftwriting.com/research)
