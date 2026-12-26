# Product Hunt Ranking Algorithm Research Notes

## Key Question 1: How does Product Hunt's ranking algorithm work? What factors influence ranking?

### Takeaway
Product Hunt ranks featured launches by "points," not raw upvotes. The exact formula is intentionally kept secret, but PH has confirmed that points combine upvotes with other engagement signals (comments, shares, click-throughs). Account quality heavily weights individual upvotes—votes from established, active members carry far more weight than votes from new or low-quality accounts. All launches start with 50 points.

### Cited Findings
- "The homepage updates dynamically based on total points that come from the upvotes each launch earns. One upvote does not always equal one point. This is dependent on several factors such as featured status, overall community engagement, authenticity of incoming votes, and more." — [Product Hunt Help Center](https://help.producthunt.com/en/articles/484938-how-is-the-homepage-ranked)
- "Every launch on Product Hunt is assigned points, which determine its ranking on the homepage. These points are calculated based on genuine engagement, including upvotes and other signals, such as comments." — [Product Hunt Help Center, Oct 2025](https://help.producthunt.com/en/articles/10275873-what-are-points)
- Points system rolled out December 2024: "The leaderboard now displays points, which are based primarily on upvotes with comments as an additional factor. Points determine the ranking." — [PH Changelog](https://www.producthunt.com/p/producthunt/changelog-december-11-leaderboard-redesign-mobile-mentions)
- "Every product on the leaderboard starts with 50 points instead of 0 or 1." — Confirmed by a user on the PH changelog thread
- "Not every upvote carries the same weight... a vote from an established, active member is worth far more points than one from an account created the day before." — [PH Launch FAQ and Myths](https://help.producthunt.com/en/articles/17734646-8-launch-faq-and-myths)
- On 344 launch days in 2026, the #1 product of the day was also the most-upvoted product 100% of the time (within a 2-upvote margin). — [Hunted.Space](https://hunted.space/how-product-hunt-ranking-works)
- Rank prediction model (PHBench, 9,306 launches): Hunter = 38% of predicted rank, Topics = 18%, Launch day = 17.7%, Makers = 10.7%, Copy = 5.2%, Links = 5.1%, Media = 3.7%, First comment = 1.6%. — [PHBench Analytics](https://phbench.com/analytics)

### Inferences
- The 50-point starting bonus means every launch begins with a baseline, but the practical impact is small relative to total vote counts.
- Since the #1 product is almost always the most-upvoted (100% of days in 2026 data), upvote volume is the dominant practical factor, even though points incorporate other signals.
- The rank-prediction breakdown shows that who hunts the product (38%) and what topics/category it's in (18%) matter more than copy, media, or links—suggesting hunter reputation and category fit are underappreciated levers.
- The secrecy around the exact formula is explicitly designed to prevent gaming.

### Gaps
- The exact weighting of comments vs. upvotes vs. shares vs. click-throughs is not disclosed and not publicly reverse-engineered with confidence.
- The precise algorithm for how account maturity/activity translates to point multipliers is not known.

---

## Key Question 2: What is the role of the "hunter" vs the "maker"?

### Takeaway
The hunter is the single largest predictor of launch rank (38% of rank prediction variance). A skilled, active hunter in the right category can dramatically improve results. However, PH explicitly states "who posts it doesn't affect ranking," and 79% of featured posts are self-hunted. The hunter's real value is in pre-launch review, network leverage, and on-launch-day community activation—not algorithmic bias.

### Cited Findings
- "Who posts it doesn't affect ranking." — [PH Help Center](https://help.producthunt.com/en/articles/17734646-8-launch-faq-and-myths)
- "79% of featured posts were by makers who self-hunted; 60% of #1 Product of the Day winners were self-hunted." — [Flo Merian's Launch Guide](https://read.cv/fmerian/launch)
- PHBench data: launches with no separate hunter averaged daily rank #15.7, vs. #7.2 for hunters with 1K–10K followers and #5.6 for 10K–50K followers. — [PHBench Hunter Finder](https://phbench.com/hunters)
- Mid-tier hunters (10–50K followers) are the sweet spot; mega-hunters (50K+) averaged #15.8 — no better than no hunter at all. — [PHBench Analytics](https://phbench.com/analytics)
- Hunter activity is a far stronger predictor than follower count: activity-to-upvote-drive correlation r=0.61 vs. follower-count-to-upvote-drive r=0.12. — [HashtagPLUS/DEV Community](https://hashtagplus.com/post/wFFjfpE6)
- Active hunters (8+ hunts/30 days) have ~15% reply rate to cold outreach; inactive hunters (>6 months) have <2%. Optimal outreach window: T-21 to T-14 days before launch. — [HashtagPLUS]
- Top hunters of 2026: Rohan Chaubey (416 featured hunts, 65 #1s, 16% #1 rate), fmerian (338 hunts, 44 #1s, 13%), Zac Zuo (321 hunts, 39 #1s, 12%), Chris Messina (238 hunts, 47 #1s, 20% #1 rate). — [Hunted.Space 2026 Data](https://hunted.space/product-hunt-in-data/2026)
- Gabe Perez (PH curation lead): "I review products — not hunters. I try to test every product that comes through... I will admit that some hunters have a knack for identifying awesome or fun tech but it doesn't really factor in to the decision." — [PH Forum AMA](https://www.producthunt.com/p/producthunt/i-decide-what-s-featured-on-the-leaderboard-ama-w-gabe-from-product-hunt)

### Inferences
- Self-hunting is not only acceptable but dominant. The hunter's primary value is pre-launch page quality feedback and on-launch-day community activation.
- The strongest hunter signal is consistent recent activity, not follower count. A hunter who hunts frequently in your specific category is more valuable than a mega-hunter with a generic audience.
- Paid hunter services carry a -25% feature probability penalty. — [PHBench]
- The PH team explicitly states they review the product, not the hunter, when deciding featuring.

### Gaps
- Whether hunter reputation directly influences the editorial featuring decision (as opposed to just upvote drive) is not confirmed.

---

## Key Question 3: What is the optimal launch timing?

### Takeaway
The consensus across multiple data sources: launch at 12:01 AM Pacific Time on a weekend day (Saturday or Sunday). Weekends have far lower competition—Saturday's median #1 needs ~310 upvotes vs. Thursday's ~417. Monday is the softest weekday. The first 4 hours (12 AM–4 AM PT) are critical: vote counts are hidden and the homepage is shuffled, so early velocity from your pre-warmed audience determines whether you land in the top 5 before counts reveal at 4 AM.

### Cited Findings
- Product Hunt day runs from midnight to midnight Pacific Time. — [PH Help Center](https://help.producthunt.com/en/articles/17734306-1-how-product-hunt-works)
- "The day starts at 8 a.m. UK time, 12 a.m. PST... for the first four hours, all products get equal airtime as the top five products that new users see." — [Tom Dekan Launch Guide](https://tomdekan.com/articles/product-hunt-launch-guide)
- "At the first count after 4 AM PT, the eventual #1 typically already has about 40% of its end-of-day upvotes." — [Hunted.Space](https://hunted.space/product-hunt-upvotes-to-rank-1)
- Median end-of-day upvotes by weekday (#1 position): Monday 404, Tuesday 412, Wednesday 417, Thursday 417, Friday 377, Saturday 310, Sunday 326. — [Hunted.Space]
- Weekend top-5 rate: Saturday 47.9%, Sunday 53.2%. Weekday top-5 rate: Monday 34.2%, Tuesday 21.2%, Wednesday 24%, Thursday 23.2%, Friday 27.9%. — [LaunchPact](https://www.launchpact.io/product-hunt-statistics)
- PandorLabs (193K products): Sunday launches reach top 5 at 6.9% (highest), Tuesday at 2.9% (lowest). Median #1 upvotes by day: Saturday 377, Sunday 416, Monday 514, Tuesday 562, Wednesday 573, Thursday 530, Friday 467. — [PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)
- ShowBuild data (1,154 launches): Monday 00:00 UTC has the highest breakout rate (66.67%, median 58 upvotes, 0.43x crowding). Monday 19:00 UTC is the most crowded trap (3.02x crowding, median 22 upvotes). — [ShowBuild](https://showbuild.co/launch-timing/product-hunt/)
- PHBench (9,304 launches, Jan 2025–Jul 2026): Sunday = median rank #4, 63% top 5. Tuesday = median rank #13, 20% top 5. — [PHBench Best Time](https://phbench.com/tools/best-time-to-launch-on-product-hunt)

### Inferences
- The data is remarkably consistent across sources: weekends are dramatically easier than weekdays for reaching the top 5/winning #1.
- Tuesday has the highest absolute upvote totals for #1 winners, but also the highest competition—it's the hardest day to stand out.
- The "best day" depends on goal: weekends for badge/rank, weekdays for traffic volume.
- The 4-hour hidden window makes pre-launch audience warm-up (email lists, social followers) the decisive early factor.

### Gaps
- Time-of-day beyond the PT midnight start is not independently variable since all launches on a given day share the same clock. However, the audience's local timezone relative to PT matters for early activation.

---

## Key Question 4: How do featured vs non-featured products differ in visibility and upvote patterns?

### Takeaway
Being featured is the single most important gate in the launch process. In 2026, only ~3–14% of launches are featured. Non-featured launches get a median of 1–2 upvotes and are effectively invisible. Featured launches get 1,000–5,000 visitors, 10–150 signups, and a median of 86–105 upvotes. The gap between featured and non-featured is not a spectrum—they barely overlap.

### Cited Findings
- In 2026: 14.3% of launches were featured. Non-featured median = 1 upvote. — [PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)
- Featured rate trend: 2022: 35.9%, 2023: 36.7%, 2024: 16.7%, 2025: 6.3%, 2026 (to Oct): 3.2%. — [GTM for One](https://www.gtmforone.com/blog/does-product-hunt-still-work)
- Unfeatured launches (2,597): median 2 votes, 1 comment. Best unfeatured got 78 votes. 86.1% got 5 votes or fewer. Featured launches (230): median 86 votes, 7 comments. Weakest featured got 57. — [Launch Notes/LaunchPact](https://launch.trysometh.ing/notes/the-featured-gate)
- Only 3 of 2,597 unfeatured launches got more votes than the weakest featured launch. — [Launch Notes]
- Featured products average 620 upvotes vs. 119 for non-featured (5x difference). #1 products average 1,079 upvotes. — [Medium/Popsters analysis of 77K launches](https://medium.com/startup-insider-edge/what-76-822-product-hunt-launches-reveal-about-startup-success-2364130a0e96)
- Non-featured products see ~70% less traffic than featured regardless of upvote count. — [Awesome Directories](https://awesome-directories.com/blog/product-hunt-launch-guide-2025-algorithm-changes/); [Shno.co](https://www.shno.co/marketing-statistics/product-hunt-launch-statistics)
- Featured launches appear on homepage, daily email, and mobile apps. Non-featured only appear on "See all" page. — [SaaS Marketing Gurus](https://saasmarketinggurus.com/product-hunt-launch/featured-vs-non-featured-on-product-hunt/)

### Inferences
- The featuring decision is editorial and subjective (criteria: useful, novel, high-craft, creative), not purely algorithmic.
- Getting featured is a harder gate than winning #1 once featured. The real competition is for the ~22–28 daily featured slots out of 600–1,500 daily launches.
- Launch page quality (tagline, demo, media) is the primary factor in the featuring decision, since editors review before and during launch day.

### Gaps
- The exact editorial criteria weighting is subjective and varies by curator (Gabe Perez leads curation as of 2025).

---

## Key Question 5: What is the actual distribution of upvotes?

### Takeaway
The upvote distribution is extremely top-heavy. In 2026, 74.6% of launches finished with 5 upvotes or fewer. The top 1% collected 20.1% of all upvotes; the top 10% collected 75.6%. A typical #1 Product of the Day needs ~377–406 median upvotes, while #5 needs ~172 and #10 needs ~107. The gap between #1 and #2 (65–76 upvotes) is much larger than between #5 and #10 (65 upvotes), showing steep drop-off at the top.

### Cited Findings
- 2026 upvote distribution: 0–1 upvotes = 33.5% of launches; 2–5 = 41.1%; 6–20 = 9.6%; 21–100 = 8.2%; 101–300 = 6.1%; 300+ = 1.5%. — [PandorLabs](https://www.pandorlabs.com/blog/product-hunt-statistics-2026)
- Top 1% of launches collected 20.1% of all upvotes; top 10% collected 75.6%. — [PandorLabs]
- Median end-of-day upvotes by rank: #1 = 377 (middle half: 324–447); #2 = 312 (269–378); #3 = 257 (214–305); #5 = 172 (147–209); #10 = 107 (96–121). Based on 171 launch days, Jun–Dec 2026. — [Hunted.Space](https://hunted.space/product-hunt-upvotes-to-rank-1)
- Highest #1 ever: Brila with 1,165 upvotes (Apr 9, 2026). Lowest winning #1: polystatus.dev with 207 upvotes (Dec 19, 2026). Median #1 in 2026: 406. — [Hunted.Space 2026 Data](https://hunted.space/product-hunt-in-data/2026)
- Top 20 threshold: ~80 upvotes (median). — [Andrii Tkachenko analysis, Dec 2026](https://atkachenko.com/what-takes-off-on-product-hunt-now-a-deep-dive-into-30-days-of-the-top-20)
- Retro App Store (2016, #12, 236 upvotes) would be ~#3–#4 today. WorldWordMap (2026, 3 upvotes) finished #80. — [Andrii Tkachenko]

### Inferences
- The upvote bar has risen dramatically since 2016. What got #12 in 2016 would be top 3 today.
- Weekend #1 winners need significantly fewer upvotes than weekday winners (310 vs. 377–417).
- The steep curve means a small lead at the top translates to outsized visibility advantage.

### Gaps
- Distribution data for 2025 and earlier years is less granular; trends are clear but specific percentile breakdowns for earlier periods are limited.

---

## Key Question 6: What tactics consistently help products rank higher?

### Takeaway
The most consistently validated tactics are: (1) pre-launch audience warm-up via "notify me" followers; (2) strong first 4 hours performance to secure top-5 positioning before vote counts reveal; (3) genuine comment engagement (winners average 57–75 comments, with 17 in the first 4 hours); (4) responding to every comment on launch day; (5) having a skilled hunter for pre-launch review and network leverage; (6) clean, honest launch page with demo/video, not just marketing images; (7) launching genuinely new products on Alpha Day for a points boost. Buying upvotes or using bot services results in severe penalties or unfeaturing.

### Cited Findings
- "Win the first 4 hours... you really need to get in that top four products. Consequently, you need to be very active from the start of the day." — [Tom Dekan (Stackfix #1 guide)](https://tomdekan.com/articles/product-hunt-launch-guide)
- Winners average 75 comments (median 57); #2–3 average 34 (median 33); #4–5 average 24 (median 18). Median comments in first 4 hours for #1 = 17. — [Andrii Tkachenko, Dec 2026](https://atkachenko.com/what-takes-off-on-product-hunt-now-a-deep-dive-into-30-days-of-the-top-20)
- Comment-to-points Spearman correlation: 0.66 (all-day), 0.52 (first 4 hours alone). — [Andrii Tkachenko]
- "Product Hunt's ranking algorithm looks not just at total upvotes, but also the rate of upvotes, the timing, and the engagement (comments, etc.). You want a strong start and then a steady stream of activity throughout the day." — [Flexprice COO](https://flexprice.io/blog/how-we-ranked-product-of-the-day-on-product-hunt)
- PH curation top mistakes: waitlist products, scheduled drafts, maker profile = product/business, jargon-heavy tagline, no product shots/videos, paid upvote services. — [Gabe Perez AMA](https://www.producthunt.com/p/producthunt/i-decide-what-s-featured-on-the-leaderboard-ama-w-gabe-from-product-hunt)
- "Using a paid service for upvotes/hunters -> this will get you unfeatured or severely impact your launch." — [Gabe Perez]
- Alpha Day: "Comments on alpha launches and comments by alpha makers will earn 3x points today." Alpha launches also get a points boost. — [PH Alpha Day](https://www.producthunt.com/contests/alpha-day)
- Paid-hunter signal penalty: -25% feature probability. — [PHBench Analytics](https://phbench.com/analytics)
- Team size effect: solo makers reach top 10 only 35.8% of the time; 5+ maker teams reach top 10 at 74.2%. — [LaunchPact Study](https://www.launchpact.io/research/product-hunt-launch-study)
- Hunted.Space notes: "The median #1 already had about 40% of its final upvotes at the first count after 4 AM PT." — [Hunted.Space Upvotes Guide](https://hunted.space/product-hunt-upvotes-to-rank-1)

### Inferences
- Comments are the strongest non-upvote signal. The correlation (0.66) suggests they may even outweigh raw upvote count in the points formula.
- Alpha Day is a high-leverage opportunity for first-time launches—3x comment points plus a points boost on a special leaderboard with less competition.
- Page quality (demo, media, clear tagline) is the gate to featuring; engagement tactics only matter after you're featured.
- Pre-launch email/Social audience building (via "notify me" followers) is the most reliable way to win the first 4 hours.

### Gaps
- The exact conversion rate of "notify me" followers to upvotes is not quantified in available sources.
- Whether Alpha Day's 3x comment multiplier also applies to upvotes or only comments is not fully specified.

---

## Key Question 7: How does Product Hunt handle spam, fake accounts, and vote manipulation?

### Takeaway
Product Hunt has a multi-layered anti-spam system: automated algorithms that detect unusual voting patterns, community reporting, and manual moderation. Votes from brand-new accounts with no history count for 0 points. The system actively monitors for bot behavior, vote rings, and coordinated campaigns and removes invalid votes in real time. Buying votes or using paid upvote services results in unfeaturing or account penalties. LLM-generated comments are also being detected.

### Cited Findings
- "Every vote counts for a different number of points on Product Hunt. An account with a recently created gmail address and no history of quality contributions: this vote will count for 0 points. An account with a company email address linked to a legitimate LinkedIn account with a history of meaningful contributions: this vote carries significant weight." — [Mike Kerzhner, PH Team](https://www.producthunt.com/p/producthunt/vote-selling-on-product-hunt)
- "If we catch this [buying votes], we try to warn you. If warnings are well received - then there's a chance to course correct. If warnings are ignored - then your launch can be impacted and at worst be unfeatured." — [Gabe Perez](https://www.producthunt.com/p/producthunt/i-decide-what-s-featured-on-the-leaderboard-ama-w-gabe-from-product-hunt)
- "We have systems in place to neutralize this type of gaming... our detection of this is very good, and our moderation actions will continue to get increasingly severe." — [PH Team, March 2023](https://www.producthunt.com/stories/let-s-talk-about-spam)
- "Our team reviews every launch and hand-picks which ones to feature... We apply our Community Guidelines and Featuring Guidelines to ensure a fair and high-quality experience." — [PH Help Center](https://help.producthunt.com/en/articles/11869098-how-does-product-hunt-ensure-fair-voting-and-prevent-spam-or-vote-manipulation)
- "If points are removed, it's because they didn't come from legitimate users. This ensures the leaderboard reflects real enthusiasm from real people, not artificial inflation." — [PH Help Center, Nov 2026](https://help.producthunt.com/en/articles/4853541-why-did-my-launch-points-go-down)
- The Michigan Daily's analysis found that Product Hunt implements "live cutting" of votes—sharp reductions in vote counts when suspicious activity is detected. — [Michigan Daily, Oct 2025](https://www.michigandaily.com/web/data/buying-prestige-on-product-hunt-how-tech-startups-manufacture-artificial-success/)
- "Users embedding requests to include strange phrases like 'me good LLM' in comments... have revealed numerous seemingly human users as bots." — [Michigan Daily]

### Inferences
- The points system itself is the primary anti-spam mechanism—it makes vote manipulation expensive because low-quality votes contribute 0 points.
- PH actively monitors during launches and removes suspicious votes in real time (visible as point drops).
- The system is sophisticated enough to detect coordinated campaigns, voting rings, and LLM-generated content.
- Account age, email domain, LinkedIn linkage, and contribution history all factor into vote quality scoring.

### Gaps
- Exact detection thresholds (e.g., how many votes from new accounts trigger a flag) are not disclosed.

---

## Key Question 8: What role do comments and engagement play in ranking?

### Takeaway
Comments are the strongest non-upvote signal in the ranking algorithm. The #1 product averages 75 comments (median 57) vs. 12 for #6–10. Comments in the first 4 hours alone have a 0.52 correlation with final rank. Comment quality matters—thoughtful, genuine comments from established community members carry more weight. Reply spamming (one comment, multiple maker replies) is detected and penalized. Products with MCP servers get ~22 comments vs. 13 without.

### Cited Findings
- Comments-to-points Spearman correlation: 0.66 (all-day), 0.52 (first 4 hours). — [Andrii Tkachenko, Dec 2026](https://atkachenko.com/what-takes-off-on-product-hunt-now-a-deep-dive-into-30-days-of-the-top-20)
- Comment counts by rank: #1 avg 75/median 57 (first 4h median 17); #2–3 avg 34/median 33 (first 4h median 10); #4–5 avg 24/median 18 (first 4h median 4); #6–10 avg 12/median 11 (first 4h median 2). — [Andrii Tkachenko]
- Big-company launches get fewer comments (median 3) vs. indie launches (median 19). — [Andrii Tkachenko]
- Marketing products get most comments (median 29.5); LLM releases fewest (median 4). — [Andrii Tkachenko]
- Products with MCP server: 22 comments vs. 13 without. — [Andrii Tkachenko]
- Record comment count of the month: hiCreator, 367 comments, 533 points. — [Andrii Tkachenko]
- "Tactic 3: Treat Launch Day Like a Full-Time Job. Reply to every comment. Morning to night. PH rewards participation. Sora got 500 upvotes but stayed #2. Why? Low engagement. They posted, then vanished." — [Inbox Experiments](https://inboxexperiments.yunuserturk.com/p/reverse-engineering-product-hunt-s-2025-algorithm)
- PH changelog (Dec 2024): "Points are based primarily on upvotes with comments as an additional factor." — [PH Changelog](https://www.producthunt.com/p/producthunt/changelog-december-11-leaderboard-redesign-mobile-mentions)
- "Makers commenting on other makers' launches = double boost." — [Apify Product Hunt Scraper docs](https://apify.com/ecomscrape/producthunt-leaderboard-scraper/api)

### Inferences
- Comments may function as a quality multiplier or additive bonus in the points formula. A product with fewer upvotes but more comments can outrank one with more upvotes but fewer comments.
- The first 4 hours of comments are a leading indicator—by California breakfast time, you can predict who will be on top.
- Authentic back-and-forth discussion (not spam replies) is what PH rewards. Reply spamming is detected and may hurt.
- Alpha Day's 3x comment multiplier makes commenting on other Alpha launches a high-ROI tactic for first-time launchers.

### Gaps
- The exact points-per-comment multiplier (especially under Alpha Day's 3x) is not publicly confirmed.
