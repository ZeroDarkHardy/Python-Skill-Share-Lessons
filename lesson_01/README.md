![The Thirteenth Chime — Blackwood Estate in the snow](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/cover.png)

# The Thirteenth Chime

**Chapter I · New Year's Eve, 2026**  
Blackwood Estate, Northern California

The last car up the mountain carried a woman who hadn't been home in four years.

At the foot of the steps, Isabelle Blackwood stopped to look at the windows of her father's study. A single lamp was burning. She lifted a hand, then thought better of it.

![Masked guests arriving at Blackwood Estate](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/estate_arrival.png)

By eleven, there were so many people in the ballroom that the pianist had to ask a guest to move her champagne off the keys. Victor Blackwood was due to speak at midnight. He'd promised an announcement about the future of his company and the family fortune.

His place beside the piano was empty.

![The New Year's Eve masquerade in the Grand Ballroom](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/masquerade.png)

The clock struck twelve. All over the room, people kissed. A few seconds later, while the last note was still hanging in the air, the clock struck **once more**.

The lights went out.

![The ballroom clock at midnight](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/midnight_clock.png)

When the lights came back on, Vivienne Cross went to fetch Victor. She found him dead in his private study. His safe stood open. The revised will was gone, along with a folder he'd asked her to put there two nights earlier.

The road down the mountain was buried in snow. Nobody had left the estate.

![The private study after Victor's death, with the safe standing open](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/private_study.png)

## Your assignment

You're the independent analysts called in to reconstruct the night. Find out who killed Victor, what was worth taking from that safe, and what he intended to say at midnight.

Write your own Python investigation. Keep the records you find and the files you open. A detail that makes no sense now may be the only way to recognize something later.

## Where to begin

Marcus Vale, the estate's security director, brings you the door log. He has one question.

> “We always get a few rejected scans at a party. Someone tries a staff door on the way to the coat check, that sort of thing. Last night I had to silence my pager. Was it the crowd, or did one credential keep getting turned away?”

Each row is one check, including automatic retries. The export covers setup through the first minutes of the new year. All clocks use estate local time. A credential identifies the account presented to the reader. It doesn't necessarily identify the person holding it.

- [`access_logs.csv`](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/lesson_01/access_logs.csv)
- [`blackwood_archive.csv`](https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/lesson_01/blackwood_archive.csv)

## The archive

The estate's archive is an index. Its two fields are `archive_key` and `resource_url`. When you have a lead, find its exact key and open the URL on that row. Preserve the prefix, hyphens and leading zeros. Even a number can be a key.

**Start with the credential that accounts for the most denials.** A case file can be indexed under a credential, a guest, a particular event or a finding. The index contains many references outside this case. A dead link means it's worth checking your evidence, not trying the next URL.

Use the links you earn rather than browsing the repository. Copy the CSV links directly into your Python workspace, or download the files if you prefer to work locally. If a clue opens an image instead of a chapter, keep investigating with the files you already have.

<details>
<summary>People at Blackwood Estate · reception portraits</summary>

<table>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/victor_blackwood.png" alt="Portrait of Victor Blackwood"></td><td><strong>Victor Blackwood</strong><br>The host. Founder of Blackwood Holdings. He had recently revised his will.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/eleanor_blackwood.png" alt="Portrait of Eleanor Blackwood"></td><td><strong>Eleanor Blackwood</strong><br>Victor’s wife. She helped organize the ball but had no part in the announcement.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/sebastian_blackwood.png" alt="Portrait of Sebastian Blackwood"></td><td><strong>Sebastian Blackwood</strong><br>Victor’s son. A creditor had been calling the estate about him all week.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/isabelle_blackwood.png" alt="Portrait of Isabelle Blackwood"></td><td><strong>Isabelle Blackwood</strong><br>Victor’s daughter. This is her first visit in four years.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/edmund_graves.png" alt="Portrait of Edmund Graves"></td><td><strong>Edmund Graves</strong><br>The family attorney. He had been handling Victor’s estate for years.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/marcus_vale.png" alt="Portrait of Marcus Vale"></td><td><strong>Marcus Vale</strong><br>Security director. Responsible for the door readers and the cameras.</td></tr>
<tr><td><img width="120" src="https://raw.githubusercontent.com/ZeroDarkHardy/Python-Skill-Share-Lessons/refs/heads/main/resources/images/lesson01/vivienne_cross.png" alt="Portrait of Vivienne Cross"></td><td><strong>Vivienne Cross</strong><br>Victor’s personal assistant. The last person to see the will before it went into the safe.</td></tr>
</table>

</details>

<details>
<summary>Marcus's note, if you're stuck</summary>

“I said the pager went off. I didn't say the door opened.”

</details>
