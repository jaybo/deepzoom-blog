---
title: Popups, Polygons - v3.33
date: 2026-12-10 12:00:00 -0800
categories: release
lastmod: 2026-12-10 12:00:00 -0800
published: true
og_image: /assets/images/Popups-and-polygons.png
---


## R2AK, Popups and Polygons


Animating the [Race to Alaska (R2AK)](https://r2ak.com){:target="_blank"} gave me the impetus to add popups and colored polygons to DeepZoom.  You'll see popups marking the start and finish lines for the race and check-in points at Seymour Narrows and Bella Bella, as well as the Canadian military test area Whiskey Golf.  And polygons delineate the race "No Go" zone where commercial traffic lanes intersect just north of Admiralty Inlet.

<div class="dz-embed">
<iframe id="theIframeR2AK"
    loading="lazy"
    title="DeepZoom: R2AK"
    style="height: 90vh"
    allow="clipboard-read; clipboard-write"
    src="{{ site.deepzoom_host }}/trip/a92q2rqz">
</iframe>
</div>

Both can be created in Chat. To create a popup:

Create a popup at the center which reads "Send Whiskey!" with no close button.  Make it appear whenever the map center is within 5 nmi.
{: .notice .copy}

Popups can be either a "popup" format using plain text  with a line to the marked point, or can be full HTML.

To create a polygon from a route named "route 1":

Add a polygon to "route 1". Make it blue with 50% transparency.
{: .notice .copy}

Note that a polygon can only be created from a route which is **disabled** (i.e., it no longer participates in the timebase).


## Routing in Chat <img src="/assets/images/claude-icon.png" style="height: 2em; vertical-align: middle; margin-left: 4px" />


Chat can now reason more deeply about routes and trips.
Here's a reasonably complex example:

Divide the route to Bella Bella into 20 nMi long segments. Color each uniquely. 
Make each new route start on the day following arrival at the previous segment at 9AM.  
Then make all of the routes to Ketchikan start on the day following arrival at the last newly created route.
{: .notice .copy}

This vastly simpllifies creating and modifying complex routing scenarios.

## Time slider

After about 7000 redesign attempts, the time readout and time slider have a new look.  When the current moment is within the slider's range, a small dot marks it. Tap or click the dot to set the time to right now.

## Historical weather

Wind, rain, and temperature data is now available back to 2023 for DeepZoom subscribers.

### Other

- Each route now has a toggle on the Routes page which can be used to exclude the route from the overall trip length calculation.  This is handy when comparing two parallel routes so they don't both get summed into the trip total.
- When adding a new route, the start time is set from the timeline position.  So move the timeline to the end to have the next route start after the last route in the trip. (Previously it was set to "right now", which was almost always wrong.)
- Terminology change: "Private Markers" are henceforth called "Trip Markers".
