# hammerOID Welcome

## Welcome to hammerOID.  

I wrote this software to address some major scaling issues and offer an easy efficiency that could be gained from proper OID tuning.  Based on my experience in a multi-faceted network and systems environment, manually tweaking and understanding the ramifications of properly, and improperly, sizing OIDs plays a critical role in keeping cacti healthy as it grows and collects even more devices and data sources.

I have written an automated seek-and-set plugin to assist in this administration and assurance aspect of the cacti platform as a whole.  I've also provided graphs to review the critical KPIs of polling on a Per-Host and Global level.

From talking with other admins it became clear that not a lot about maxOID sizing was known, and from my experience and previous articles, 

## Background

Hammer-OID is a Cacti plugin designed to give insight to overall poller health and provide automated machine learning performance tools for setting optimum OIDs.

1) Insight is provided defacto with graphs based on internal table information provided by Spine poller.  This by itself is a very useful feature of hammerOID plugin.
2) Automatic OID "hammering" is not turned on by default, but doing so provides some amazing "overnight" insight into the performance of end equipment when OIDs are shifted and played with.  The overall goal is a shorter poll time for devices, acheived either by reducing network traffic, or by playing nice with the nuance of different remote system types.

The problem with OID selection in Cacti is that it is often overlooked and depending on the scenario or end-host equipment either contributes very greatly or insignificantly to the overall polling health of the cacti ecosystem.  

In large deployments (>100,000 data sources) or in installations where critical polling interval is too close for comfort (just slightly less than 5 minutes), this script can greatly reduce the overall time required to compete a poll cycle.

## Challenges encountered with OIDs

* It is most often left to defaults, or is adjusted without knowing exactly what is happening behind the scenes.
* Some devices lock up (IBM AMM cards for example) if the requested OIDs are too low
* Some devices use exorbinantly large OID strings which cause rework of the Spine poller to make requests that fit in a single UDP query (F5 VIP OIDs are very lengthy)
* A sweet spot exists to reduce overall poll time on a per-host basis, which can be found through experimentation, but that's time consuming

## More Information 

A previous article I wrote on how to tune OIDs and the theory behind it.
http://realworldnumbers.com/cacti-tuning-how-to-set-maximum-oids-per-get-request/

