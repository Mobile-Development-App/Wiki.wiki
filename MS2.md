# Micro-Sprint 2 Deliverable

## Index
- [Micro-Sprint 2 Deliverable](#micro-sprint-2-deliverable)
  - [Index](#index)
  - [1. Selection of Problems](#1-selection-of-problems)
    - [Smart Spending Tracker (Finance Autocategorization)](#smart-spending-tracker-finance-autocategorization)
    - [Uncensored Video Platform (Adult-Friendly Creator Freedom)](#uncensored-video-platform-adult-friendly-creator-freedom)
    - [Direct Connection Between Restaurants and Farmers](#direct-connection-between-restaurants-and-farmers)
    - [Inventory problems in a supermarket (AInventory)](#inventory-problems-in-a-supermarket-ainventory)

  - [2. Interview Structure](#2-interview-structure)
    - [Questions for Problem: Smart Spending Tracker (Finance Autocategorization)](#questions-for-problem-smart-spending-tracker-finance-autocategorization)
      - [Version implemented by Angel Peñaranda](#version-implemented-by-angel-peñaranda)
      - [Version implemented by Santiago Orduz](#version-implemented-by-santiago-orduz)
    - [Questions for Problem: Adult-Friendly Video Platform (Less Restrictive Creator Freedom)](#questions-for-problem-adult-friendly-video-platform-less-restrictive-creator-freedom)
      - [Version implemented by Juan Felipe Ledesma](#version-implemented-by-juan-felipe-ledesma)
    - [Questions for Problem: Direct connection between restaurants and farmers](#questions-for-problem-direct-connection-between-restaurants-and-farmers)
      - [Version implemented by Brayan Estiven Salcedo](#version-implemented-by-brayan-estiven-salcedo)
    - [Questions for Problem: Inventory problems in a supermarket](#questions-for-problem-inventory-management-for-small-businesses)
      - [Version implemented by Daniel Felipe Torres Lopez](#version-implemented-by-daniel-felipe-torres-l%C3%B3pez)
      - [Version implemented by Luis Borbon](#version-implemented-by-luis-borbon-holguin)
  - [3. Interviews](#3-interviews)
  - [4. Interview Situations](#4-interview-situations)
    - [Interview 1 Situations](#interview-1-situations)
    - [Interview 2 Situations](#interview-2-situations)
    - [Interview 3 Situations](#interview-3-situations)
    - [Interview 4 Situations](#interview-4-situations)
    - [Interview 5 Situations](#interview-5-situations)
    - [Interview 6 Situations](#interview-6-situations)
  - [5. Journey Maps](#5-journey-maps)
  - [6. Brainstorming Process](#6-Brainstorming-Process)
    - [Divergence](#divergence)
    - [Convergence](#convergence)
  - [7. Video of the solution prototype](#7-video-of-the-solution-prototype)

---

## 1. Selection of Problems

### Smart Spending Tracker (Finance Autocategorization)
University students often lose track of their spending not because they don’t care, but because purchases happen quickly and are hard to remember later. Many students use multiple payment methods (debit card, credit card, digital wallets, family cards), which spreads expenses across different apps and statements. Bank apps usually show unclear merchant names and don’t reliably categorize transactions into meaningful groups like food, transport, entertainment, or dates/partner. Manual expense tracking is time-consuming and easy to forget, so small purchases (coffee, snacks, rides) quietly add up. As a result, students may overspend without noticing and only realize it when their balance drops or the month ends. There is a need for a simple tool that automatically organizes spending across payment methods, helps users confirm unclear transactions, and provides practical tips and alerts to reduce overspending without compromising privacy.

### Uncensored Video Platform (Adult-Friendly Creator Freedom)
Many viewers and creators feel that mainstream video platforms have become overly sanitized over the last decade not because audiences only want “family-friendly” content, but because monetization rules, algorithmic penalties, and unclear moderation guidelines push creators to self-censor. As a result, creators avoid mature language, edgy comedy, and controversial-but-legitimate discussions, often “coding” their speech, bleeping words, or reshaping topics to stay eligible for recommendations and revenue. For viewers, this can make content feel less authentic, less spontaneous, and more repetitive, especially for adult audiences who want unfiltered humor and honest commentary. When people try to find “raw” content elsewhere, they typically bounce across multiple platforms (clips, forums, livestreams), which is fragmented and unreliable. There’s a need for a dedicated platform that supports adult-oriented creative freedom while still enforcing clear, consistent boundaries against harassment, hate, doxxing, and dangerous content using strong age-gating, user-controlled content filters, transparent moderation decisions, and recommendation controls so the experience stays fun and authentic without becoming toxic or unsafe.


### Direct Connection Between Restaurants and Farmers

Small and medium-sized restaurants usually depend on wholesale markets or intermediaries to purchase fruits, vegetables, grains, dairy products, and eggs. While these channels offer convenience, they often introduce frequent price fluctuations, inconsistent quality, and limited transparency about product origin. Restaurant owners may receive products that arrive damaged due to poor packaging or long transportation routes, forcing returns and disrupting daily operations. Visiting farms directly is not a realistic option for most restaurants because of time, logistics, and transportation costs. At the same time, many farmers struggle to reach urban buyers directly and must sell through intermediaries who reduce their profit margins. This creates a disconnect between producers and restaurants that could otherwise benefit from more stable relationships. There is a need for a digital solution that connects restaurants directly with farmers, providing reliable product information, quality standards, logistics coordination, and trustworthy delivery mechanisms, so restaurants can access consistent-quality products efficiently while farmers gain fairer access to buyers.

### Inventory problems in a supermarket (AInventory)

Some shopkeepers has a inefficient inventory management in businessesor supermarkets that handle a wide variety of products and operate under time and resource constraints. The lack of clear processes and appropriate tools for stock control makes it difficult to accurately determine actual inventory levels, which can lead to shortages, overstocking, and financial losses. Furthermore, conducting inventory counts while the business is still operating increases the likelihood of errors and discrepancies between records and reality. Overall, this situation affects decision-making, purchasing planning, and the sustainability of the business, highlighting the need to improve inventory control and organization methods.

## 2. Interview Structure

To better understand this problem, we designed a semi-structured interview focused on students’ spending habits, pain points with tracking expenses, privacy concerns, and expectations for an automated categorization app. The interview moves from basic context questions to deeper exploration of challenges, then validates the proposed solution and closes with feedback and willingness to test a prototype.

### Questions for Problem: Smart Spending Tracker (Finance Autocategorization)

#### Version implemented by Angel Peñaranda

| Step | Question | Purpose |
|---|---|---|
| **Introduction** | - Good afternoon do you mind if I record this conversation? <br>- What’s your name and how old are you? <br>- Where do you study, and how long have you been studying there? <br>- What program or major are you studying? <br>- Do you manage your own spending, or do you share expenses with your family or a partner? | - Get consent to record. <br>- Gather participant profile. <br>- Understand financial autonomy/support. |
| **Context & Habits** | - Which payment methods do you use most: debit card, credit card, cash, or digital wallets? <br>- Do you regularly use more than one card or account? Why? <br>- How do you currently track your spending? <br>- How often do you check your bank transactions? <br>- In a typical week, what categories do you spend the most on? | - Understand spending setup and routines. <br>- Detect fragmentation across accounts. <br>- Identify top spending categories. |
| **Challenges** | - What’s the most frustrating part about tracking your expenses? <br>- Have you ever checked your statement and not understood what a transaction was? <br>- Do you ever forget what a purchase was for by the next day? <br>- Do small purchases like coffee, snacks, or rides add up more than you expect? <br>- Have you ever run out of money earlier than expected during the month? | - Identify key pain points. <br>- Validate hidden spending patterns. <br>- Understand consequences (stress/anxiety, running out early). |
| **Needs & Expectations** | - If an app automatically categorized your purchases, would you use it? Why or why not? <br>- What categories would be most useful for you? <br>- Would you rather the app auto-categorize everything, or ask you when it’s unsure? <br>- What would be more valuable: weekly/monthly summaries or real-time notifications after each purchase? | - Validate desirability and adoption. <br>- Define useful categories. <br>- Choose interaction model. <br>- Prioritize feedback timing. |
| **Advice / Recommendations** | - Would you want tips to help you spend less? What kind of tips feel helpful vs. annoying? <br>- Would you prefer gentle suggestions or strict limits/alerts? <br>- In what situations would you want an overspending alert? | - Validate coaching features. <br>- Understand tone preferences. <br>- Identify high-value alerts and triggers. |
| **Privacy & Trust** | - Would you feel comfortable connecting your bank accounts or cards to an external app? Why or why not? <br>- What information would you NOT want the app to access (for example: card number, CVV, PIN)? <br>- What would make you trust the app more in terms of privacy? | - Identify adoption barriers. <br>- Define minimum acceptable data access. <br>- Discover trust-building requirements. |
| **Alternative Solutions** | - If you couldn’t use an app like this, how would you solve the problem today? | - Understand current workaround and limitations. |
| **Closing** | - Thank you so much for your time and insights. <br>- Would you be open to testing a prototype later? <br>- Would you like to be informed about the results or progress of this project? | - Close respectfully. <br>- Keep contact for testing and follow-up. |

#### Version implemented by Santiago Orduz

| Step | Question | Purpose |
|------|----------|---------|
| **Introduction** | - Do you manage your own spending? | - Understand level of financial independence. |
| **Context & Habits** | - What kind of expenses do you usually have during a normal week? <br>- How clear are you about how much money you spend in a month? <br>- How often do you check your bank balance or transactions? | - Understand everyday spending behavior. <br>- Assess awareness of monthly expenses. |
| **Current Tracking** | - Do you currently track your expenses in any way? <br>- How do you usually try to control your spending? | - Identify existing tracking methods. <br>- Understand current coping strategies. |
| **Challenges** | - Have you had a situation where you realized you spent more money than expected? <br>- What is the most frustrating part about managing your expenses? <br>- Do small purchases add up more than you expect? | - Identify main pain points. <br>- Reveal hidden or underestimated spending patterns. |
| **Experience with Tools** | - Have you ever used an expense tracking app? <br>- Why did you stop using it? | - Understand limitations of existing solutions. <br>- Identify reasons for abandonment. |
| **Needs & Expectations** | - If an app automatically categorized your expenses, would you use it? Why or why not? <br>- What would an expense app need to do for you to use it regularly? | - Validate interest in automation. <br>- Identify key adoption drivers. |
| **Closing** | - Would you be open to testing a prototype in the future? | - Validate willingness to engage in future stages. |

### Questions for Problem: Adult-Friendly Video Platform (Less Restrictive Creator Freedom)

#### Version implemented by Juan Felipe Ledesma

| Step | Question | Purpose |
|---|---|---|
| **Introduction** | - Good afternoon do you mind if I record this conversation? <br>- What’s your name and how old are you? <br>- How often do you use YouTube (or similar platforms), and what do you mainly watch? <br>- Do you ever upload content or have you considered creating content? | - Get consent to record. <br>- Gather participant profile. <br>- Understand usage level and content preferences. <br>- Identify whether they’re a viewer, creator, or both. |
| **Context & Habits** | - Which platforms do you use most for video content (YouTube, TikTok, Instagram, Twitch, others)? Why those? <br>- In a typical week, what kinds of content do you watch the most (comedy, pranks, gaming, commentary, podcasts, etc.)? <br>- Do you follow creators known for “edgier” humor or more mature language? <br>- When you want more “raw” or uncensored content, where do you usually go? | - Map current ecosystem and platform choices. <br>- Identify primary content categories. <br>- Understand demand for mature/edgy content. <br>- Detect fragmentation and current workarounds. |
| **Challenges** | - Have you ever felt a creator was holding back or self-censoring? Can you describe a recent example? <br>- What restrictions bother you the most (language, topics, demonetization, age restrictions, recommendation limits, unclear rules)? <br>- Have you seen videos where words are censored/bleeped or creators “talk in code” to avoid penalties? How did it affect your experience? <br>- How often do you feel content is “watered down” compared to older YouTube? <br>- What happens when creators push boundaries do you notice removals, strikes, shadowing, or fear of demonetization? | - Validate the core pain: self-censorship and loss of authenticity. <br>- Identify the most impactful restrictions. <br>- Measure effect on viewer satisfaction and trust. <br>- Understand perceived platform enforcement patterns. |
| **Needs & Expectations** | - If a platform existed like YouTube but more adult-friendly (less restrictive on mature language and edgy humor), would you use it? Why or why not? <br>- What type of “freedom” matters most to you: language, jokes, controversial topics, prank content, or something else? <br>- What would “too far” look like what content would make you stop using it? <br>- Would you prefer the platform to be “anything goes,” or “freer but with clear boundaries”? What boundaries? | - Validate desirability and adoption. <br>- Define which freedoms actually matter. <br>- Identify hard limits and red lines. <br>- Clarify the right moderation model. |
| **Safety, Moderation & Community** | - What rules should still be non-negotiable (harassment, hate, doxxing, dangerous content, etc.)? <br>- How should moderation work: automated filters, human review, community reporting, or a mix? <br>- What would make moderation feel fair and not random? <br>- What tools would you want as a user (block creators, report, hide topics, control recommendations)? | - Design safe constraints without killing freedom. <br>- Choose realistic moderation approach. <br>- Identify fairness/transparency requirements. <br>- Define essential user safety controls. |
| **Age-Gating & Personalization** | - How should the platform handle age restrictions in a serious way? <br>- Would you use content filters (toggle mature language, dark humor, pranks, controversial topics)? Which filters matter? <br>- Would you prefer default settings that are “safe,” or do you want to customize everything from the start? | - Validate feasibility of adult-only positioning. <br>- Define personalization expectations. <br>- Decide default UX strategy. |
| **Business Model & Incentives** | - How do you think creators should make money on this platform (ads, subscriptions, tipping, sponsorships, revenue share)? <br>- Would you pay for a subscription if it meant fewer ads and more creative freedom? If yes, what price range feels reasonable? <br>- What would make you trust that the platform won’t become restrictive again over time? | - Understand economic viability. <br>- Validate willingness to pay. <br>- Identify long-term trust risks (platform drift back to censorship). |
| **Alternative Solutions** | - If you couldn’t use a platform like this, how do you solve this problem today (other platforms, forums, clips, VPN, older videos, etc.)? <br>- What do you dislike about your current workaround? | - Understand current coping strategies and gaps. <br>- Identify opportunity areas for differentiation. |
| **Closing** | - Thank you so much for your time and insights. <br>- Would you be open to testing a prototype later? <br>- If this platform existed, what’s the one feature that would make you recommend it to friends? | - Close respectfully. <br>- Keep contact for testing and follow-up. <br>- Capture the strongest “must-have” value driver. |

### Questions for Problem: Direct connection between restaurants and farmers  

#### Version implemented by Brayan Estiven Salcedo  

| Step | Question | Purpose |
|------|---------|---------|
| Introduction | - Do you mind if I record this conversation?<br>- We are students developing a proof of concept for a digital platform to improve how restaurants acquire agricultural products. We are not selling anything; we only want to understand your experience and validate this idea. | - Obtain consent to record.<br>- Explain interview purpose and scope. |
| Business Context | - Could you briefly tell us about your restaurant and the type of food you offer? | - Understand restaurant profile and cuisine type. |
| Current Procurement Process | - How do you currently acquire fruits, vegetables, and other agricultural products?<br>- Do you work with fixed suppliers or with multiple suppliers?<br>- How often do you purchase these products? | - Identify sourcing channels.<br>- Understand supplier structure.<br>- Determine purchasing frequency. |
| Experience with Current Process | - What do you value the most about your current suppliers?<br>- What do you like the least about the current purchasing process?<br>- Have you had problems with prices, quality, or availability? | - Identify strengths of current system.<br>- Reveal main pain points.<br>- Validate core problems. |
| Costs & Pricing | - Do you consider the prices you currently pay to be fair?<br>- How important is reducing ingredient costs for your business?<br>- Do you think buying directly from farmers could help you improve costs? | - Understand price perception.<br>- Measure importance of cost reduction.<br>- Validate perceived value of direct sourcing. |
| Technology Usage | - What digital tools do you currently use to place orders?<br>- Would you be willing to use an application to manage ingredient purchasing? | - Assess digital maturity.<br>- Validate openness to technology adoption. |
| Perception of the Idea | - What do you think about a platform that connects restaurants directly with farmers?<br>- What benefits do you see in such a solution?<br>- What concerns would you have about using it? | - Validate desirability of the concept.<br>- Identify perceived advantages.<br>- Surface adoption barriers. |
| Validation & Features | - If a pilot version of this platform existed, would you try it?<br>- What functionalities do you consider indispensable? | - Measure early adoption intent.<br>- Prioritize key features. |
| Closing | - Is there anything else you would like to add about your ingredient purchasing process?<br>- Thank you very much for your time. Your opinion is very valuable for our proof of concept. | - Capture additional insights.<br>- Close interview respectfully. |

### Questions for Problem: Inventory Management for Small Businesses

#### Version implemented by Daniel Felipe Torres López

| Step | Question | Purpose |
|---|---|---|
| **Introduction** | - Do you mind if I record this conversation?<br>- What is your name and the name of your business?<br>- Where is your supermarket located? | - Obtain consent to record.<br>- Identify the interviewee and business context.<br>- Establish geographic and operational setting. |
| **Business Context** | - Approximately how many different products do you manage?<br>- Do you manage inventory by yourself or with additional staff? | - Understand inventory scale.<br>- Identify who is responsible for inventory management. |
| **Current Inventory Process** | - How long does it usually take to complete a full inventory count?<br>- Do you perform inventory while the store is open to customers? | - Measure time impact of inventory tasks.<br>- Identify interruptions during daily operations. |
| **Complexity of References** | - Do your products have different sizes, flavors, or versions?<br>- Does each variation have a different barcode? | - Identify complexity caused by product variations.<br>- Validate barcode-related difficulties. |
| **Challenges** | - What makes the inventory process take so much time?<br>- Which part of the process feels the most tiring or inefficient? | - Identify main pain points.<br>- Validate need for process improvement. |
| **Proposed Solutions** | - Would a system with preloaded barcodes make inventory faster?<br>- Would you consider paying for an external team to help with inventory and technical support? | - Validate interest in automation tools.<br>- Evaluate willingness to pay for support services. |
| **Pricing & Automation** | - Do you currently calculate product prices manually?<br>- Would you like the system to automatically add a profit margin when you enter product costs? | - Identify pricing-related issues.<br>- Validate interest in automated pricing. |
| **Stock & Expiration Control** | - Would alerts for product expiration dates be useful?<br>- Would you like notifications when stock reaches a low level? | - Reduce losses from expired products.<br>- Improve restocking decisions. |
| **Value Perception** | - Which of these features would save you the most time?<br>- Which feature would be essential for you to use the app? | - Identify highest-value features.<br>- Prioritize development focus. |
| **Closing** | - Do you think an inventory management app would help your business?<br>- Would you be willing to test the app in the future? | - Measure adoption interest.<br>- Enable future testing and follow-up. |

#### Version implemented by Luis Borbon Holguin

| Step | Question | Purpose |
|------|---------|---------|
| Introduction | - Do you mind if I record this conversation?<br>- What is your name and the name of your business?<br>- Where is your supermarket located? | - Obtain consent to record.<br>- Identify the interviewee and business context.<br>- Establish geographic and operational setting. |
| Business Context | - Approximately how many product references do you manage?<br>- Do you manage inventory yourself or with additional staff? | - Understand inventory scale (700–1,000 references).<br>- Identify workload concentration and responsibility. |
| Current Inventory Process | - How long does it take you to complete a full inventory count?<br>- Do you perform inventory while the store is open to customers? | - Measure time impact (≈ one week).<br>- Identify operational interruptions during business hours. |
| Complexity of References | - Do products usually have multiple sizes or flavors?<br>- Does each variation have a different barcode? | - Identify complexity caused by product variants.<br>- Validate barcode-based inventory challenges. |
| Challenges | - What makes the inventory process take so long?<br>- Which part of the process feels the most exhausting or inefficient? | - Identify main pain points (manual scanning, interruptions).<br>- Validate need for optimization. |
| Proposed Solutions | - Would a preloaded barcode database speed up your inventory process?<br>- Would you pay for an external team to perform inventory and provide technical support? | - Validate interest in software automation.<br>- Confirm willingness to pay for outsourced inventory services. |
| Pricing & Automation | - Do you currently calculate product prices manually?<br>- Would you like the system to automatically apply a profit margin (e.g., 15%) when entering costs? | - Identify pricing pain points.<br>- Validate automation of profit margin calculation. |
| Stock & Expiration Control | - Would alerts for product expiration dates be useful for your business?<br>- Would you like the system to notify you when stock reaches a minimum level? | - Reduce losses due to expired products.<br>- Improve restocking decisions and availability. |
| Value Perception | - Which of these features would save you the most time?<br>- Which feature would you consider essential for adopting the app? | - Identify highest-value features.<br>- Prioritize development focus. |
| Closing | - Would you be willing to use or test an improved inventory app?<br>- May we contact you again for follow-up or prototype testing? | - Measure adoption intent.<br>- Enable future validation and iteration. |


---

## 3. Interviews

To explore this problem, we conducted one in-depth interview. For the interview, we included:

- The full audio recording  
- A full transcript  
- A short summary in audio format (no longer than 5 minutes)

> **Note:** Professor Camilo clarified that each interview should have its own individual summary (so we did one summary per interview).

The table below lists the interview along with links to all supporting materials.

| № | Interviewer | Interviewee | Problem | Full Interview | Interview Summary |
|---|---|---|---|---|---|
| 1 | Angel Peñaranda | Juanes | Smart Spending Tracker (Finance Autocategorization) | [Full audio](https://uniandes-my.sharepoint.com/:v:/g/personal/a_penarandap_uniandes_edu_co/IQDUb9KBOoIESLz56yQUgzBaAR8pXCym2P9lWo-eS06cZJM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=arDV66) <br><br>[Interview transcript](https://uniandes-my.sharepoint.com/:w:/g/personal/a_penarandap_uniandes_edu_co/IQAcsqN1Rv-UQprc81YHdH70AU3HaI3fCcNLUUYsTMzBlm0?e=S69nPV) | [Interview Summary](https://uniandes-my.sharepoint.com/:u:/g/personal/a_penarandap_uniandes_edu_co/IQCL29IDWre0Q4ZNj3qKPj7_AS3n_8NmcSBPo3Rrssv0RGE?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=XQNnSd) |
| 2 | Santiago Orduz | Juan Felipe Cano | Smart Spending Tracker (Finance Autocategorization) | [Full audio](https://drive.google.com/file/d/14SAM3F0UWpYEZ80eolIpHTx7NU1ZHHZL/view?usp=drive_link) | [Interview Summary](https://drive.google.com/file/d/1Akv6uEOjbF85szf5S8w9WPWwFL_4NcRt/view?usp=drive_link) |
| 3 | Juan Felipe Ledesma | Andresito | Explicit youtube | [Full audio](https://youtu.be/2qhzXpovhWY) | [Interview Summary](https://youtu.be/fMjqCafHAkc) |
| 4 | Luis Borbon Holguin | Edna Romero | Inventory in supermarket | [Interview Audio](https://uniandes-my.sharepoint.com/:v:/g/personal/l_borbonh_uniandes_edu_co/IQCo8n4mwluOSY39buGj_n73ATPYEo8QtD-5pMQhw2ZM-nk?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=8ZmBae) | [Interview Summary](https://uniandes-my.sharepoint.com/:v:/g/personal/l_borbonh_uniandes_edu_co/IQBltsFQiu2NRqMsSLRo2L6mAZK-rvyvISHbipYpNWahjyo?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=WjJS6F) |
| 5 | Brayan Estiven Salcedo | Luis Antonio Hernandez | Direct connection between restaurants and farmers | [Full audio](https://drive.google.com/file/d/13MrBK5x96FOyHbsLsK3HCBL22B2VXXQM/view?usp=sharing) <br><br> [Interview transcript](https://drive.google.com/file/d/1u5LoOQZXNKCjD8NUH3vC9ruZYW97g_K_/view?usp=sharing) | [Interview summary](https://drive.google.com/file/d/13MrBK5x96FOyHbsLsK3HCBL22B2VXXQM/view?usp=sharing) |
| 6 | Daniel Felipe Torres López | Luis Eduardo Romero| Inventory in supermarket | [Full audio](https://drive.google.com/file/d/12BbIgIfOzvAIOLWw4bMjHHf6phh2vQZm/view?usp=sharing) | [Interview Summary](https://drive.google.com/file/d/1rynGfdNk1V7XP1cnZ3RsShjHmpiH1FPE/view?usp=sharing) |


---

## 4. Interview Situations

### Interview 1 Situations  
Interviewer: Angel Peñaranda  
Interviewee: Juanes

| Situation | What? | How? | Why? | Who? |
|---|---|---|---|---|
| 1 | A student uses multiple payment methods and struggles to keep spending organized. | Uses debit, credit, and digital wallets across different accounts and checks transactions every few days. | Spending is fragmented across platforms, making it hard to get a clear picture. | Students with more than one card/account. |
| 2 | Manual expense tracking feels heavy and inconsistent. | Logs purchases in a tracking app (Buddy), but often forgets to register transactions. | Manual tracking depends on memory and constant effort, so it fails under real routines. | Students trying to budget but lacking time for manual logging. |
| 3 | Small purchases accumulate and cause overspending. | Buys frequent small items (especially coffee), which feel insignificant but add up monthly. | Micro-spending is easy to ignore and hard to remember later. | Students with frequent day-to-day purchases. |
| 4 | Unclear merchant names create confusion and anxiety. | Reviews statements and sometimes can’t recognize transactions or recall their purpose. | Bank descriptions are vague and memory fades quickly. | Students who rely on statements to track spending. |
| 5 | The solution is attractive but privacy is the main barrier. | Would try auto-categorization, prefers being asked when the app is unsure, and wants clear summaries. | Convenience matters, but adoption requires strong privacy guarantees. | Students open to fintech tools but sensitive to privacy. |

### Interview 2 Situations

Interviewer: Santiago Orduz  
Interviewee: Juan Felipe Cano

| Situation | What? | How? | Why? | Who? |
|---------|------|------|------|-----|
| 1 | A student has weekly expenses but lacks clarity about total monthly spending. | Relies on checking the bank balance instead of tracking individual expenses. | The balance alone does not reveal spending patterns or categories. | Students managing their own finances. |
| 2 | Expense tracking attempts are short-lived. | Tries using an expense tracking app but stops after a few days. | Manual input feels tedious and provides no immediate value. | Students who want to budget but lack consistency. |
| 3 | Small daily purchases accumulate unnoticed. | Spends frequently on food, coffee, and small outings. | Micro-expenses feel insignificant individually but add up quickly. | Students with frequent small transactions. |
| 4 | Overspending causes stress and financial anxiety. | Notices low account balance late in the month. | Lack of visibility prevents proactive financial decisions. | Students concerned about saving and financial control. |
| 5 | Automation is attractive if it reduces effort. | Would use an app that automatically categorizes expenses with minimal interaction. | Reducing friction increases the likelihood of sustained use. | Students looking for low-effort financial tools. |

### Interview 3 Situations  
Interviewer: Juan Felipe Ledesma  
Interviewee: Andresito

| Situation | What? | How? | Why? | Who? |
|---|---|---|---|---|
| 1 | A viewer feels mainstream platforms have become “watered down” and less authentic. | Watches YouTube frequently and notices creators bleep words, avoid certain topics, or change their tone to stay safe. | Platform rules and monetization pressure push creators to self-censor, reducing spontaneity and authenticity. | Adult viewers and older teens who value raw, honest humor and commentary. |
| 2 | The viewer struggles to find “uncensored” content in one reliable place. | Switches between platforms (clips, Twitch, Reddit/Twitter, older videos) to find the raw version of content. | Content is fragmented across different spaces; what’s removed or restricted on one platform appears elsewhere inconsistently. | Viewers who actively search for edgy/mature content and dislike platform-hopping. |
| 3 | Creators’ fear of penalties affects the viewing experience directly. | Notices coded language, heavy censoring, clickbait titles, and overly safe content strategies. | Creators avoid demonetization, strikes, reduced reach, or removal so they optimize for safety rather than originality. | Viewers of comedy/commentary/prank content; creators who depend on platform revenue. |
| 4 | The idea of an adult-friendly platform is appealing, but safety boundaries are critical. | Reacts positively to “more freedom,” but immediately worries about toxicity if there’s no control. | Viewers want adult freedom (language, edgy humor) without harassment, hate, doxxing, or harmful behavior taking over. | Users who want mature content but still want a safe, non-toxic community. |
| 5 | Trust depends on strong age-gating, filters, and transparent moderation. | Wants serious age verification, content toggles (mature language, dark humor, pranks), block/report tools, and clear moderation explanations. | A freer platform must protect users and remain fair; otherwise it becomes unsafe or “turns restrictive again.” | Adults willing to try an alternative platform, especially if control + transparency are built-in. |

### Interview 4 Situations  
Interviewer: Luis Borbon Holguin  
Interviewee: Edna Romero

| Situation | What? | How? | Why? | Who? |
|----------|-------|------|------|------|
| 1 | Count between 700 and 1,000 product references. | By scanning each barcode individually while the store remains open to the public. | Because the process becomes lengthy due to the wide variety of sizes and flavors for each product. | Edna Romero (business owner). |
| 2 | Register the basic information of each item in the system. | By implementing a preloaded national database within the software. | To speed up the process and avoid manually entering the information for each barcode from scratch. | Software developers and Edna Romero. |
| 3 | Set the final selling price of the products. | By configuring the software to automatically apply a profit margin (e.g., 15%) over the entered cost. | Because the current system does not handle costs, and the owner must calculate and set each price manually. | Edna Romero assisted by the App’s functionality. |
| 4 | Control product expiration dates and inventory levels. | Through App features that generate expiration alerts and notify minimum stock levels in storage. | To prevent products from expiring on shelves and ensure that merchandise is always available for sale. | Edna Romero through system monitoring. |



### Interview 5 Situations

Interviewer: Brayan Estiven Salcedo

Interviewee: Luis Antonio Hernandez

Situation | What? (Observed Situation) | How? (Manifestation in Practice) | Why? (Underlying Cause) | Who? (Stakeholders Affected)
-- | -- | -- | -- | --
1 | Dependence on centralized wholesale markets for food procurement. | The restaurant purchases most fruits, vegetables, and staples through large wholesale hubs such as Abastos instead of dealing directly with producers. | Centralized markets simplify logistics by aggregating suppliers, but limit visibility into origin and producer conditions. | Restaurant owners, kitchen managers, wholesale vendors.
2 | High variability and unpredictability of ingredient prices. | Prices fluctuate significantly between weeks or even days, forcing frequent menu cost adjustments or profit margin absorption. | Agricultural supply is influenced by seasonality, climate, intermediaries’ pricing strategies, and demand shocks. | Restaurant owners, accountants, menu planners.
3 | Inconsistent product quality and occasional physical damage. | Products sometimes arrive bruised, overripe, or improperly packaged, leading to partial waste or emergency repurchasing. | Long transportation chains and multiple handling stages increase deterioration risk. | Chefs, kitchen staff, inventory managers.
4 | Strong emphasis on minimizing time spent on purchasing activities. | The owner prefers fast, one-stop procurement even if quality or transparency is reduced. | Small businesses operate with limited staff, making time a critical operational resource. | Small restaurant owners, managers.
5 | Openness toward a platform enabling direct farmer-restaurant connections. | The interviewee expresses willingness to test a digital solution if it demonstrates reliability and convenience. | Perceived potential to improve cost control, quality consistency, and sourcing transparency. | Early adopters, tech-savvy restaurant owners, farmers.
6 | Need for reliability, traceability, and fulfillment guarantees. | Requires that orders arrive on time, match specifications, and offer accountability mechanisms. | Direct sourcing introduces perceived risk without institutional safeguards. | Professional buyers, suppliers, platform operators.

### Interview 6 Situations  
Interviewer: Daniel Felipe Torres López  
Interviewee: Luis Eduardo Romero

| Situation | What? | How? | Why? | Who? |
|----------|-------|------|------|------|
| 1 | Manage inventory for a small grocery store. | By manually recording products using basic digital tools such as Microsoft Word. | Because the business needs to keep track of products, but current tools are limited and slow. | Luis Eduardo Romero (business owner). |
| 2 | Register income and expenses from daily operations. | By writing down how much is paid to suppliers and how much is earned from product sales. | To maintain financial control and meet DIAN reporting requirements. | Luis Eduardo Romero. |
| 3 | Generate invoices required by DIAN. | By manually entering product values and transaction details for each invoice. | Because existing tools do not automate invoice generation. | Luis Eduardo Romero. |
| 4 | Store historical business information. | By keeping records in different formats, including digital files and handwritten notes. | Because previous data must be preserved for reference and legal purposes. | Luis Eduardo Romero. |
| 5 | Transition to a new inventory management system. | By migrating existing records into a new application with guidance and support. | To centralize all information in one system and reduce repetitive manual work. | Luis Eduardo Romero with technical assistance. |


## 5. Journey Maps
### Smart Spending Tracker (Finance Autocategorization)

![Journey Map](https://github.com/user-attachments/assets/c0c5d644-4bc7-4491-a934-6f349f80d227)

### Inventory problem in supermarket (AInventory)
![Journey Map](https://github.com/user-attachments/assets/d18e0b2d-adbf-425d-bbf2-d717f64d5e9a)




## 6. Brainstorming Process

Our brainstorming session took place on **Friday, January 23**, during **class time**. The goal was to turn what we had learned from interviews and our problem definitions into **clear solution ideas** for the **two problems we were focusing on at that moment**:

- **Smart Spending Tracker (Finance Autocategorization):** helping students understand and organize their spending automatically across multiple cards/accounts, using categories, summaries, and useful alerts.
- **Inventory Management for Stores:** helping small shop owners manage products, stock levels, pricing, and alerts (such as low stock or expiration).

Since we already had insights from the interviews and early problem statements, we used those as the base to brainstorm possible features, user flows, and app approaches for both topics. This activity belongs to the **Ideate** stage in the Design Thinking process: we first created lots of ideas fast, and then organized them to see which directions looked most promising.

### Divergence

We started with a Divergence phase, focused on producing **many ideas before deciding** which ones were best. During this part:

- Everyone shared ideas freely without filtering too early.
- We avoided judging ideas while they were being proposed.
- We included both realistic and more creative ideas to explore more possibilities.
- Because we were working in person, we discussed ideas out loud and wrote them down quickly so we could group them later.

The images below show the complete brainstorming board. To make the information easier to read, we **split the brainstorm into two sections**, one for each problem.

## Problem 1 — Smart Spending Tracker (Finance Autocategorization)

![BRAINSTORM (2)](https://github.com/user-attachments/assets/b4112284-2ef9-4835-bc0f-3126dda6b32d)

## Problem 2 — Inventory Management for Stores

![Problem2](https://github.com/user-attachments/assets/65fef422-b876-42b6-8a8d-a725da1732ea)

### Convergence

Once we had a big list of ideas from the Divergence phase, we switched to **Convergence** by zooming in on **Problem 2 — Inventory Management for Stores**. We picked this problem because it felt the most practical, had strong real-life value, and the ideas naturally connected into a clear app concept.

In this step, we weren’t trying to “cut” ideas. The point was to **make sense of everything** we wrote down and turn it into a few strong directions. So instead of removing ideas, we organized them to see what features actually belong together.

What we did in Convergence:

* Went through every idea from the brainstorming board
* Put similar ideas into the same groups (based on what they solve)
* Noted which concepts kept showing up across different people
* Turned those repeated ideas into bigger feature blocks that could shape the app

To keep it simple, we created a **new board** under the Divergence one and dragged each sticky note into a “cluster” (one cluster = one feature theme). This made it easier to see the main building blocks of the solution and how they could fit into one consistent inventory tool.

The image below shows the **Convergence board**, where the ideas are grouped into categories for Problem 2.

![Converge](https://github.com/user-attachments/assets/bd94956e-d9fd-43ee-87de-744a8f391b50)

This approach helped us turn a big list of scattered ideas into a clear set of themes, which will steer what we build and test next.

## 7. Video of the Solution Prototype

Below you will find the demonstration video of the solution prototype, where each team member explains and supports the functionalities they implemented.

[![Solution Prototype Video](https://img.youtube.com/vi/IikwJtEuFIQ/0.jpg)](https://youtu.be/IikwJtEuFIQ)

Additionally, we attach the Figma prototype so you can explore in detail all the screens and functionalities of the mockup:

[Figma](https://coffee-mind-69929893.figma.site)


