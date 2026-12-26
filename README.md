# Meetup Operations Tracker

**The rest of the operation.** From 2012 to 2022 I founded and ran Green Mountain Babywearers, a Vermont nonprofit that helped families learn to carry their babies. It went by a few earlier names before 2017, including Babywearing International of Greater Burlington. The [lending library](https://github.com/armcclary/lending-library-tracker) was one program. This repo shows the work that made every meetup run: signing families in, staffing the room, and recruiting, training, and keeping an all-volunteer team.

Our main meetup was on the second Saturday of every month. I ran it for ten years and missed only one or two. I usually gave the welcome talk, I made sure every meetup was staffed, I floated wherever help was needed, and for a long time I stored and managed the lending library myself, until I handed it off to another volunteer.

> **About the data:** The original records no longer exist. This repo recreates the system with sample data: made-up attendees, volunteers, and shifts for one year. The patterns mirror what I saw running the group.

![Dashboard preview](dashboard_preview.png)

## How a meetup ran

```mermaid
flowchart TB
  subgraph before["Before the meetup"]
    direction LR
    V[Volunteers sign up<br/>SignUpGenius] --> S[Every station staffed]
    H[Families place holds<br/>on carriers] --> L[Lending library packed<br/>hold tags pulled]
  end
  subgraph during["At the meetup"]
    direction LR
    A[Families arrive] --> D[Sign-in and waiver<br/>paper, then tablets] --> W[Welcome and overview<br/>scaled to the crowd] --> F[Carrier stations<br/>hands-on instruction]
    F --> M[Membership signup<br/>and checkout<br/>Google Form]
    F --> P[Hold pickups<br/>at the end]
    P --> M
  end
  before --> during
  classDef pre fill:#DDEBF7,stroke:#1F3864,color:#1F3864
  classDef day fill:#E2EFDA,stroke:#375623,color:#375623
  class V,S,H,L pre
  class A,D,W,F,M,P day
  style before fill:#F3F8FC,stroke:#1F3864,color:#1F3864
  style during fill:#F4F9F1,stroke:#375623,color:#375623
```

**Sign-in.** Every adult signed in at the door. Signing meant agreeing to our liability waiver, and each person signed and dated it. If two adults came together, both signed, not one person signing for the family. Guests gave a phone and email. Members could just write "member," since we already had their information.

**Welcome and overview.** Before anyone went to a station, I gave a general introduction: who we are, what families were coming into, and what was about to happen. I scaled it to the room. For 10 people, a quick hello. For 100 people sitting there, the full rundown: here's everything you need to know, here's how the stations work, come ask questions.

**Instruction before checkout.** Families got hands-on instruction at the carrier stations before borrowing anything, so they left knowing how to use it safely. Then they could join as members and check out a carrier at the same table, through one Google Form.

**Tags and holds.** I set up a tagging system: every carrier had a small library ring with a paper tag naming the item. Families could place holds ahead of time. Instead of setting the carrier aside, we pulled its tag, so other families could still try it on at the meetup. The family who held it took it home at the end.

**Stations.** Volunteers signed up ahead of time through SignUpGenius. Each meetup needed two volunteers at sign-in and membership, two at lending library checkout, and two at soft structured carriers and meh dais, which were always the busiest station. Ring slings and wraps each needed one. Busy meetups got an extra floater. If we ended up overstaffed, the extra volunteer floated wherever help was needed, though that rarely happened. We were a tight-knit community, and people showed up.

## Tech stack

| Tool | What it did |
|---|---|
| Paper sign-in sheets, then tablets | Guest sign-in and waiver. We moved to tablets once we had a third one. |
| Google Forms and Sheets | Membership signups and lending library checkouts |
| SignUpGenius | Volunteer signups for each station |
| Facebook page and group | Marketing, events, and our public community |
| Volunteers-only Facebook group | How the team worked async and stayed connected between meetups |
| PayPal and a card reader | Memberships and fees |
| Library rings with paper tags | Every carrier tagged with its item name, and tags pulled to mark holds |

## Building the team

Every volunteer, me included, was unpaid. That was what we had at the time, not what I'd choose today: looking back, I'd [apply for grants to pay the people doing the work](https://github.com/armcclary/lending-library-tracker#the-biggest-thing-id-change-funding). With an all-volunteer team, recruiting, training, and keeping people mattered as much as anything that happened on a Saturday.

**Training.** New volunteers went through a [three-month training program](volunteer-training.md) that I built. Month one covered inclusion, meeting etiquette, safety basics, and ring slings. Month two covered the hard conversations (forward-facing out, narrow-based carriers, DIY, and recalled or counterfeit carriers), plus soft structured carriers and meh dais. Month three was practice: real meeting scenarios, then wraps. Sign-in was part of month one, so new volunteers could help right away.

**Inclusion as policy.** Training covered inclusive language: "caregiver" instead of assuming a gendered role, no assumptions about partners, and awareness of adoption, surrogacy, foster care, formula feeding, and caregivers who aren't parents.

**Consent first.** Volunteers never touched someone's carrier, baby, or belongings without asking, even to fix a fit problem.

**Keeping the team together.** I ran relationship-building and team-building events for our volunteers, and the volunteers-only Facebook group kept everyone connected between meetups.

## Our biggest event: International Babywearing Week

Every October, we ran a full week of events for International Babywearing Week. The center of it was a raffle fundraiser held alongside our regular meetup. It drew about double the crowd of a normal meetup, and it helped pay for the rest of the year. Other events and fundraisers filled out the week, including low-cost family photos.

> **About the numbers:** The sample data shows an average of about 47 adults per meetup and 70 in October. The real event was bigger than that, at about double a normal meetup.

```mermaid
flowchart TB
  subgraph lead["1 to 2 months before"]
    direction LR
    A[Donation requests sent<br/>from one template] --> B[Donors become sponsors<br/>thanked on Facebook] --> C[Prizes grouped<br/>into raffle packages]
    D[Bigger space found] --> E[Extra help recruited<br/>volunteers and partners]
  end
  subgraph week["The week"]
    direction LR
    F[Raffle fundraiser<br/>and regular meetup] ~~~ G[Low-cost<br/>family photos] ~~~ H[Other events<br/>and fundraisers]
  end
  subgraph funds["What it paid for"]
    direction LR
    I[New lending<br/>library carriers] ~~~ J[Space rental for meetups<br/>and workshops] ~~~ K[Volunteer gift bags<br/>in later years]
  end
  lead -->|Tickets sold on Facebook,<br/>at earlier meetups, and at the door| week
  week --> funds
  classDef pre fill:#DDEBF7,stroke:#1F3864,color:#1F3864
  classDef day fill:#E2EFDA,stroke:#375623,color:#375623
  classDef pay fill:#FFF2CC,stroke:#7F6000,color:#7F6000
  class A,B,C,D,E pre
  class F,G,H day
  class I,J,K pay
  style lead fill:#F3F8FC,stroke:#1F3864,color:#1F3864
  style week fill:#F4F9F1,stroke:#375623,color:#375623
  style funds fill:#FFFBF0,stroke:#7F6000,color:#7F6000
```

**Prizes were donated.** I started one to two months ahead, using a standard letter we could send to any business. In return for a donation, we promoted the business on our Facebook page, so donors were really sponsors. Many prizes came by mail, and I drove around to pick up a lot of the rest.

**Tickets went on sale early.** We sold them through Facebook, at the couple of meetups before the event, and at the door.

**Space came first.** For years we met in a very small space, and this was the one time each year I went looking for a bigger one. Later, our regular space was large enough to hold it.

**It took more people.** The regular meetup still ran, so the raffle needed its own help. This is when I asked volunteers' partners to pitch in too.

**The money had a job.** It bought new carriers for the [lending library](https://github.com/armcclary/lending-library-tracker) and paid rent on our spaces. We used free spaces when we could, but a monthly meetup plus a monthly workshop meant two spaces to cover. Once we'd grown, it also paid for volunteer gift bags.

**What I'd do differently:**

- **Share the decisions.** I put together a lot of the raffle packages myself, because everyone was volunteering and I wanted to keep it easy for them. Looking back, I wonder if some of them wanted more of a say. Today I'd ask.
- **Thank volunteers sooner.** I'd have started the gift bags earlier, not waited until we'd grown.

## What's in this repo

| File or tab | What it does |
|---|---|
| **Dashboard** | Headline numbers and four charts: attendance by meetup, volunteers needed vs. showed up, the trained volunteer roster, and staffing coverage by station |
| **Analysis** | Inputs, key findings, and tables by meetup, station, and training cohort. Every number is a formula. |
| **Sign-In Log** | One row per adult per meetup, with waiver, member status, and sign-in format |
| **Volunteer Schedule** | One row per shift, laid out like a SignUpGenius export |
| **Volunteers** | The roster, training dates, and shifts worked |
| `volunteer-training.md` | The three-month volunteer training curriculum |

The staffing needs per station and the attendance that calls for an extra floater are inputs on the Analysis tab. Change them and everything updates.

## The analysis

These findings come from the sample data in this repo:

1. **561 adult sign-ins across 12 monthly meetups.** Attendance grew from 31 in January to 70 at the busiest meetup, in October.
2. **Every adult signed the waiver.** Two adults came together 86 times, and both signed each time.
3. **We collected only what we needed.** Members wrote "member" instead of their contact details. Only guests gave a phone and email.
4. **32 families joined as members** at the sign-in table.
5. **Training fixed the staffing gap.** The first three meetups were short-staffed, with 4 trained leaders for 8 volunteer spots. Once the first training cohort finished in April, every meetup was fully staffed for the rest of the year.
6. **We protected the front of the room first.** When we were short, sign-in and checkout were staffed first, since every family passed through them. Sign-in was covered at every meetup, while the carrier stations ran at 75% to 83%.
7. **Trainees helped from day one.** Volunteers in training covered 17 sign-in shifts.
8. **Busy months were predictable.** The 2 meetups that crossed 55 adults and needed a floater were the months with big community events, so we knew when to staff up.
9. **The roster grew from 4 to 14** trained volunteers over the year, through three training cohorts.
10. **Sign-in went digital in September,** once we had a third tablet.

## What I learned

- **Training is how you scale a volunteer team.** More signups didn't fix staffing. Trained volunteers did.
- **Give new people a real job right away.** Starting trainees at sign-in helped the meetup and helped them learn the community.
- **Protect what every family touches.** When we were short, covering sign-in and checkout first kept the meetup running for everyone.
- **Collect only what you need.** Waivers had to be signed by every adult. Contact details didn't have to be collected twice.
- **Culture is part of operations.** The team-building events and the volunteers-only group are why people stayed.

## What I'd do differently today

- **Track volunteer hours.** Shifts are in the schedule, but hours are what funders want to see. Together with the lending library data, they'd make a strong case for grants that pay the people doing the work.
- **Go digital sooner.** Paper sign-in worked, but tablets made attendance counts instant.
- **Plan training cohorts from attendance.** Attendance growth showed when we'd need more volunteers, months before we felt it.

## Related

- [Lending Library Tracker](https://github.com/armcclary/lending-library-tracker): the checkout system and analysis for the carrier lending library.
- [Matching Dashboard](https://github.com/armcclary/matching-dashboard-2021): a different kind of project, a team performance dashboard I first built in Excel in 2021.
- [Marketing Dashboard](https://github.com/armcclary/marketing-dashboard-2021): connecting web, email, and booking data with fuzzy matching, recreated with sample data.

## Files

- `Meetup_Operations.xlsx`: the workbook. It's all formulas and standard charts, so it opens in desktop Excel, Excel for the web, or Google Sheets.
- `dashboard_preview.png`: a screenshot of the Dashboard tab.
- `volunteer-training.md`: the volunteer training curriculum.

## About

Built by **Amanda McClary** ([LinkedIn](https://www.linkedin.com/in/amanda-mcclary/) · [GitHub](https://github.com/armcclary) · [Tableau Public](https://public.tableau.com/app/profile/amanda.mcclary/vizzes)).
