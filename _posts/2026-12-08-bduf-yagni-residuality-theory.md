---
title: "BDUF, YAGNI, or Residuality Theory?"
layout: blog
description: "Software architecture is supposed to address key technical questions, such as how software is structured, as well as how non-functional requirements and quality attributes are addressed. However, the environment and requirements change constantly. We should be prepared for that. But how is this possible when we don't know what the future will bring?"
tags:
- BDUF
- YAGNI
- Residuality Theory
---

## BDUF

One approach is **Big Design Up Front**. The goal is to create a
sophisticated system that can meet all possible requirements because
it is highly flexible. This leads to several problems:

- The architecture becomes complex because it is designed to be
  flexible, and flexibility increases complexity.
- Unfortunately, experience shows that flexibility is often provided
  in the wrong places. In that case, the added complexity does not
  deliver any benefits, because the system cannot easily be
  adapted to new requirements after all.
- Flexibility is a difficult goal in itself. The most flexible thing
  there is is a programming language. With a programming language, you
  can implement virtually anything. If you add programmability to a
  system, it becomes highly flexible and powerful. For example, you
  can play [Doom in
  Excel](https://www.youtube.com/watch?v=m3K7wUTX-SY) or [simulate a
  Turing machine](https://www.felienne.com/archives/2974), even though
  Excel is supposed to be just a spreadsheet. Often, software systems
  only become useful when they restrict this flexibility to a specific
  domain. Users can then use the system to solve their business
  problems. Excel, as a generic tool for working with numbers, needs
  to be highly flexible. A system designed to solve a specific
  business problem may and probably should not.
  
Sometimes, BDUF results in systems that can represent arbitrary data
or logic but do not provide any concrete business logic, or in which
concrete business logic is merely a special case of generic logic. In
practice, this almost always leads to a very poor implementation of
the business logic, even though the business logic is supposed to be
the actual value of the system.

In practice, BDUF has led to absurdly complicated systems.
{: .callout }

In practice, BDUF has led to absurdly complicated systems. Rather than
paying off their higher implementation costs later through easy
extensibility, they have effectively failed because of their
additional complexity. I know of one project that invested tens of
millions in developing an extremely generic solution. Eventually, a
heavily reduced version for just one specific use case went into
production, and even that happened with considerable
difficulty. Implementing and supporting that specific use case
directly would certainly have been much faster and cheaper.

## YAGNI

As a reaction to BDUF, the motto **"You Ain't Gonna Need It"** emerged
within Extreme Programming (XP) around the turn of the
millennium. Whenever a potentially useful future feature was
discussed, YAGNI was supposed to be the answer. As a radical
counterpoint to BDUF, only what was absolutely necessary right now
should be implemented. This creates a clear focus on the business
logic and business value that are currently needed. So YAGNI initially
seems sensible.

YAGNI replaces BDUF's radical flexibility with a radical focus on the
current challenge.
{: .callout }

But it is just as radical as BDUF. It replaces BDUF's radical
flexibility with a radical focus on the current challenge. Yet any
information about a possible feature is information that could help to
improve the architecture. Simply ignoring such information does not
seem helpful. Shouldn't we at least evaluate it and examine its
potential impact?

Neither approach therefore really answers the question of how to deal
with unknown future requirements. Both BDUF and YAGNI have obvious
weaknesses that make them unsuitable as general-purpose approaches.

## Residuality Theory

Barry O'Reilly [offers another
strategy](](https://software-architektur.tv/2025/09/19/episode279.html))
for addressing this fundamental challenge.

In his view, all successful architects initially work in a way that
considers not only current requirements but also evaluates an
architecture against requirements or scenarios that have not yet been
defined in detail.

If the architecture cannot accommodate these requirements or fails in
a particular scenario, the requirement or scenario and possible
solutions are investigated. Perhaps a solution could also help with
other requirements. Based on this analysis, a decision is made about
whether to adapt the architecture.

Stressor are intended to put the architecture under stress so that it
can be evaluated.
{: .callout }

These requirements act as **stressors**: they are intended to put the
architecture under stress so that it can be evaluated.

One example Barry gives is electric vehicle charging stations. A
potential stressor is a scenario in which a customer has forgotten
their identification card. If there is no alternative way to
authenticate, the customer has to be turned away and will presumably
be disappointed with the product.

One possible solution is a system that recognizes license plates and
allows customers to use the charging station if the plate matches a
registered vehicle. The question is whether such a license plate
identification system would be a useful extension of the
architecture - maybe it could also solve other problems?

It could also help identify vehicles that have damaged the charging
station. License plate recognition might therefore actually be a good
architectural extension that is useful in several different
situations.

Another example: A system calculates what should happen in warehouses
the following morning based on input data processed overnight. Now
imagine receiving an order during the day that needs to be shipped
immediately. The batch-based overnight-approach no longer works
because it can only provide new instructions to the warehouses
the following morning.

This stressor therefore breaks the batch concept. An alternative would
be to design the system so that every order is an event that can
potentially be propagated to the warehouses immediately. This would
make it possible to ship an order almost instantly.

The question now is whether there are other scenarios that could
benefit from events as well. Events could, for example, also be used
for simulations. What if a large number of orders for a particular
product arrive under the current circumstances? Or what if a large
number of returned products come in? An event-based approach might
also make such simulations easier to implement.

Stressors might also be ignored.
{: .callout }

Stressors might also be ignored. For example, if electric cars were
banned in Germany in favor of combustion-engine vehicles, or their
sale was severely restricted, building charging stations might no
longer be worthwhile. So should the architecture also support the sale
of fossil fuels? It may make sense not to consider this scenario any
further, because the entire market opportunity would disappear.

The scenarios do not necessarily have to be realistic. The goal is not
to predict reality but to stress the architecture and, potentially,
arrive at a better result. In other words, by examining how the
architecture responds to these stressors, we arrive at an architecture
that may also perform better in scenarios we cannot yet anticipate.

License plate recognition and the event-based approach should
therefore also prove useful in other, as yet unknown scenarios. The
goal is not to create a highly generic architecture like the one
resulting from BDUF, which makes decisions reversible. Instead,
concrete architectural decisions are validated and adjusted where
necessary.

## Does It Work?

This leads to a fundamental thesis of Residuality Theory: There are a
small number of architectural options worth evaluating. They can be
discovered through randomly selected stressors. These options then
improve the architecture in ways that also make it more effective in
scenarios that are not yet known.

The fundamental thesis of Residuality Theory: There are a small number
of architectural options worth evaluating.
{: .callout }

If this thesis is incorrect, the approach makes no sense: either too
many stressors have to be considered, or they do not help cover
unknown future requirements.

Anecdotal evidence was not sufficient for Barry. It turns out that
similar concepts exist in other fields. For example, Residuality
Theory draws on complexity theory and Stuart Kauffman's Random Boolean
Networks. Kauffman conducted research primarily in the field of
biology.

So the approach has not only proven itself in practice, but there is
also a theoretical explanation for why it works.

This all might sound confusing. Barry sees Residuality Theory as
similar to object orientation: it is an approach that requires a
fundamental change in mindset. A few paragraphs in an article or a
one-hour discussion are certainly not enough to fully understand or
implement the concept. Barry has already written an entire
[book](https://leanpub.com/residuality) on the subject.

## Conclusion

At first glance, it seems pointless to design an architecture with
unforeseen changes in mind. BDUF responded to this challenge with
abstract and generic architectures that were too complicated to
implement and sometimes even neglected the actual problem in favor of
flexibility.

YAGNI was the exaggerated counterpoint: simply implement the specific
use case without considering any challenges beyond it.

Residuality Theory seems to offer an approach that makes it possible
to "harden" architectures against future requirements. It is an
approach that has proven itself in practice and is also built on a
sound theoretical foundation.

*This is a translation of my [German article at Java
Magazin](https://entwickler.de/software-architektur/bduf-yagni-oder-residual-theory-dieses-prinzip-bereitet-ideal-auf-unvorhergesehene-anderungen-vor).*
