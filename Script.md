# The Internet Constantly Forgets

## Intro

<!-- TODO: Write this lol -->

## The Beginning

<!-- TRANSITION CARD -->

The internet started to become relevant to the normal people around the 1970s when internet-connected computers became more widespread and accessible by the John Developers of the world.[^1]

We were already able to communicate directly from person to person.
For those unaware of this phenomenon, this is called "talking".

Computers were also capable of transmitting data to another computer, although in a language humans don't understand... usually.

It wasn't until 1972 when they made the first form of email software that was capable of both reading **and sending** email.

This allowed humans to communicate to a computer, which communicates to another computer, which communicates to another human.[^1]

It made communication between researchers and developers **way** more efficient.

Instead of talking to the person right next to you, you email them instead!
What a marvelous technology indeed.

However, this apparent laziness was undeniably useful.

Everyone wanted their hands on this technology!
So they, too, can avoid talking to people.

Sent emails were stored in a centralized storage or delivered directly to the recipient's machine, then ultimately landing on a mail spool inside their mainframe.

These were massive machines&mdash;half mechanical, half electronic in nature.

But storage was scarce and expensive, costing around 31.5 today-dollars *per **kilo**byte*.
<!-- NOTE: The today-dollars was from 2020. See citation. -->

That might not sound like *that much* considering the technology back then, but consider this:

You're an engineer at a bank in 1960, and they allocate you a 7.2-megabyte disk pack to store all the customer records, alongside the transaction logs, and the operating system and its programs.

Each customer record contains these things, and you gotta store as many of them as possible.

If you try to store John Customer's record verbatim, it'll fit just fine.
In fact, you can fit nearly 55,000 of them in a single disk.
<!-- TEXT: 1234567890; Johnathan Averaige Customer; $420,069.67; 1960/04/01; Active, Standard Account, No Hold, No Overdraft, Standard Charges -->
<!-- 54,961 records to be exact -->

But, remember, you still have to store all the computer bits and transaction logs.

Processors back then were **way** slower than even the one in your mouse, so data compression was out the window.

And, a lot of these can be longer or shorter than in other records, which&mdash;for technical reasons about hard drives I won't get into&mdash;is not viable.
<!-- NOTE: I am talking about data fragmentation. -->

So, logically, you limit each item to a fixed size and truncate as needed.
<!-- TEXT: 1234567890; John A Customer; +00042006967; 600401; A; S; N; N; S -->

Since all of them have a fixed length, you can identify where each character belongs, which means you can completely omit the separators, cutting the length down from 131 to **48** characters.
<!-- TEXT: 1234567890John A Customer+00042006967600401ASNNS -->

This allows you to store over 100,000 customer records in just 5 megabytes of storage, leaving room for software and transaction logs.
<!-- TEXT: 104,166 records to be exact -->

<!-- That's 4000 sad customers because you decided the 19 was too important. You don't want 4000 sad customers, do you? -->

Banks benefitted from inherently being private, and they were notoriously risk-averse, so data was often backed up to tape or paper.
Needless to say, there wasn't much concern from customers losing their data.

But, unlike banks, little chinwags between researchers weren't nearly as concerned about their communications getting lost.

If it **were** to get lost, well, just send it again!

That's not to say it wasn't inconvenient, but it was a helluvalot better than walking across the room~!

And if a conversation was important enough, it was often printed on paper, making it completely immune to water damage.
<!-- Verbal irony -->

Alternatively, they would archive them onto magnetic tapes for long-term storage, which was relatively standard by this point.

The rest of it, however, would simply be lost to history.

We don't know how much of that information would be useful or interesting to us now, but this likely marks one of the first losses of data attributable to the internet: Limitations of current technology

<!-- Add "Limitations of technology" to the list -->

## Commercial Internet

<!-- TRANSITION CARD -->

Before HTML, you could only send virtual boobies to your friends and employers using ASCII art.

*After* HTML, you could get fired in HD **and** in color.

According to Tim Berners-Lee, the inventor of HTML, only **70** World Wide Web servers existed at all **in the entire world** by May of 1993.
By the end of 1994, that number ballooned to over **10,000** servers.[^3]

Governments, corporations, and individuals alike have adopted the use of the computers and the internet to transmit and store information.

People were so busy building their new presence online that nobody really stopped to consider just how fragile these systems would be.

As the turn of the millennium approached, a critical program began to surface&mdash;the Y2K bug.

TL;DR Oversimplification: Many programs only stored the last 2 digits of the year.
This meant that the year 2000 would be indistinguishable to computers as the year 1900.

As mentioned earlier, this practice was very common in the preceding decades because storage was expensive.

But since high-capacity hard drives and other forms of storage were becoming cheaper and more common, it wasn't nearly as much of a problem anymore.

The problem remained because 

For something that seemed so harmless on the surface, you'd be surprised by how much chaos it caused.

It was estimated that the global damage caused by the bug would cost around 400 to 600 billion dollars to fix.

Some even began stocking up on basic supplies and withdraw large amounts from banks, fearing the damage would be akin to an apocalypse.

To be fair, this fear wasn't entirely unjustified.

Data processing was often done using unit record equipment and punch cards with very short character limits.

To quote, "\[I\] was proud of the fact that I was able to squeeze a few elements of space out of my program by not having to put a 19 before the year. Back then, it was very important. \[...\] It never entered our minds that those programs would have lasted more than a few years."

However, as the year 2000 came closer, computer programmers were proactively resolving this issue, with many opting to use formats that allowed for much larger date values.

So when the new millennium arrived... a whole lotta nothing happened.

Few still experienced major issues, but it wasn't nearly as prevalent as many had believed.

See, the 


And even though this wasn't an exercise of loss of data, it served as a warning that our dependence on the increasingly online world leave us vulnerable to the failure of the systems that run it.

Chief among which, is the storage and access to data.

---

Sources

[^1]: Internet History - Early Internet: <https://internethistory.org/early-internet/>
[^2]: Our world in Data - Historical price of computer memory and storage: <https://ourworldindata.org/grapher/historical-cost-of-computer-memory-and-storage/>
[^3]: Internet History - Commercialization: <https://internethistory.org/commercialization/>
