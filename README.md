<a name="opening"></a>
<div align="center">

<sub>🎬　DEVPRATYUSHH　 /　 DIRECTOR’S CUT</sub>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=18&duration=2400&pause=1100&color=2BAE98&center=true&width=340&lines=01+%2F+Disposable+chat+rooms;02+%2F+Self-hosted+cinema;03+%2F+Data+in+the+wild" alt="Chat rooms, self-hosted cinema and data in the wild" />

# Hey, I am Pratyush Mishra. 👋

I built disposable chat rooms. Six years later, the repo is still here.

**Computer Science & Data Science · CSVTU · India**

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=111827) ![Python](https://img.shields.io/badge/Python-306998?style=for-the-badge&logo=python&logoColor=white) ![Jellyfin](https://img.shields.io/badge/Jellyfin-6945A5?style=for-the-badge&logo=jellyfin&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-1265BC?style=for-the-badge&logo=docker&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-C94212?style=for-the-badge&logo=ubuntu&logoColor=white)

[Projects](#now-playing) · [Research](#research-notebook) · [Open source](#open-source) · [Flashback](#bonus-footage) · [All repositories ↗](https://github.com/devpratyushh?tab=repositories)

</div>

---

I like building things people can use together. That started with a chat room, grew into a social platform, and eventually led to a question that has ruined many a movie night. *Are we actually watching the same frame?*

These days I also spend a lot of time with household surveys and genetic data. In both projects, I’m curious about what gets lost when you use one population’s data to make decisions about another.

<a name="now-playing"></a>

## 🍿 Now playing

### 🎧　01　[Mellettem](https://github.com/devpratyushh/Samerow-V2)　·　Movie nights across time zones

Two people are watching the same film. One wants the original audio with subtitles. The other wants a dub. When someone pauses to get snacks, both screens should stop.

That’s the split I built around in Mellettem. Friends share a playback timeline but choose their own audio and subtitles. The host can connect a Jellyfin server without setting up port forwarding.

`JavaScript` `Jellyfin` `Playback synchronisation`

### 🎓　02　[WBJEE Predictor](https://github.com/devpratyushh/WBJEE-PREDICTOR)　·　After the rank comes the spreadsheet

Once you have an entrance exam rank, the next question is which college and branch combinations to put on your list. I built a Python project to explore that question using past counselling cutoffs.

A closing rank tells you where a previous round ended. I’d use it to build a shortlist and leave room for surprises when the next round opens.

`Python` `Admissions data` `Decision support`

### 🖥️　03　[Homelab v1](https://github.com/devpratyushh/homelab-v1-archive)　·　One VM, ten-plus services

I put more than ten services on a single Ubuntu Server 24.04 LTS virtual machine and managed them with Docker Compose. I’ve kept the first version around as a snapshot of the trade-off. One machine made the whole setup easy to find. It also gave everything the same point of failure.

`Ubuntu Server` `Docker Compose` `Self-hosting`

<a name="research-notebook"></a>

## 🔬 Research notebook

### 🌾 IIT Bombay · Food distribution and public policy

**How much does a statewide average hide about what families eat?**

I work with India’s Household Consumption Expenditure Survey to study the Public Distribution System (PDS). One part of the project compares the mix of rice, wheat and coarse grains in households’ PDS baskets across districts.

<details>
<summary>How I test whether geography helps</summary>

I estimate a cereal mix for the whole state and another for each district. Then I compare both estimates against households in survey areas left out of the calculation. Holding out entire areas helps test whether the pattern carries over to a new place.

There’s a limit to what that comparison tells us. The grain a household obtains through the PDS reflects what’s available as well as what the family wants. A closer match alone can’t tell us whether a different allocation would improve nutrition.

</details>

### 🧬 IIT Bhilai · Computational genomics

**Do the same genetic markers tell us as much in different populations?**

I study genetic variation associated with fetal haemoglobin (HbF). My work starts with published genome-wide association studies and asks how their findings might carry over to an Indian study.

<details>
<summary>Why I look beyond the strongest association</summary>

Nearby genetic variants often travel together through generations. A marker can therefore serve as a useful proxy for another variant in one population and a poor proxy in another.

I compare marker frequencies and these patterns of inheritance across reference populations, focusing on BCL11A, HBS1L–MYB and the β-globin region. That helps identify which markers warrant a closer look. Testing their association with HbF in India still requires measured HbF data from participants.

</details>

<a name="open-source"></a>

## 🛠️ Open source

🔋 **[Nectarlink · Device batteries in the desktop tray](https://github.com/devpratyushh/nectarlink/commit/ab2811abe876c5a939f7fb3ddd94f1429fa08358)**

A tooltip only has so much room. For [issue #1846](https://github.com/thtbee/nectarlink/issues/1846), I added a read-only menu row for each reported battery. Disconnected devices disappear from the list, and the stop-sharing command stays at the top so it’s always in the same place.

<a name="bonus-footage"></a>

## 🎞️ Bonus footage

<details>
<summary><b>Rewind to the early JavaScript years</b></summary>

[Talkative](https://github.com/devpratyushh/Talkative) had disposable chat rooms and a fairly optimistic view of how wide your screen was. Then came [Circle](https://github.com/devpratyushh/circle), where I tried building a whole social platform with multimedia sharing.

I still like the idea of giving people a place to hang out online. These days it comes with subtitles.

</details>

📷 Away from the terminal, I shoot photos and make short films. If you’ve built something for watching movies together, I’d love to hear how you handle the moment someone’s Wi-Fi gives up.

<div align="center">

[Back to the opening credits ↑](#opening)

</div>
