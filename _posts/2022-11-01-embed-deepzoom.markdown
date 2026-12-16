---
title: Embed DeepZoom - v2.8
date: 2022-10-01 15:41:20 -0800
categories: release 
lastmod: 2022-10-01T20:44:01.227Z
og_image: /assets/images/trip-icw.png
draft: false
---

### Embedding DeepZoom in your own website

DeepZoom can be embedded in your own website via an iframe.  You can specify a particular trip or page to be loaded via the URL passed in the `src` parameter.
Here are some typical examples:

<div class="dz-embed">
    <iframe id="iFrame1"
        loading="lazy"
        title="DeepZoom embedded iFrame1"
        allow="geolocation; screen-wake-lock; web-share; clipboard-read; clipboard-write; fullscreen"
        src="{{ site.deepzoom_host }}/trip/pxv5bhd2">
    </iframe>
</div>


The HTML:
```
<div style="margin-top: 20px">
    <iframe id="iFrame1"
        title="DeepZoom embedded iFrame1"
        allow="geolocation; screen-wake-lock; web-share; clipboard-read; clipboard-write; fullscreen"
        style="display: block; width: calc(100% - clamp(8px, 18vw - 64px, 44px)); height: 85vh; max-height: 720px; border: 0; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.3)"
        src="https://www.deepzoom.com/trip/pxv5bhd2">
    </iframe>
</div>
```

Notice that these are fully functional instances of DeepZoom, not just a movie playing.  Browsers block GPS location, screen wake lock, sharing, clipboard and fullscreen inside an iframe unless the `allow` attribute lists them, as above.

### Load a trip
This is the most flexible means of specifying the location, zoom, layers, tab displayed, and virtually all of the settings in DeepZoom.
You can optionally customize the user experience by adding a script to the trip.
[https://www.deepzoom.com/doc/index.html](https://www.deepzoom.com/doc/index.html)

[https://www.deepzoom.com/trip/4jvmcnf6](https://www.deepzoom.com/trip/4jvmcnf6)
{: .notice--warning}

### Load a marker
If you want to always zoom to a particular public or trip marker, use `marker/{markerID}` as in:

[https://www.deepzoom.com/marker/a61cae5ca877eb87218b82fbdaebe599](https://www.deepzoom.com/marker/a61cae5ca877eb87218b82fbdaebe599)
{: .notice--warning}

### Load a clipboard link
Clipboard links let you set most state variables in DeepZoom. Use `s/{StateID}` as in:

[https://www.deepzoom.com/s/20250101-6TTprQ1xJf](https://www.deepzoom.com/s/20250101-6TTprQ1xJf)
{: .notice--warning}

For more info on clipboard links, see [https://blog.deepzoom.com/release/copy-link/](https://blog.deepzoom.com/release/copy-link/)
{: .notice--warning}

### Set initial conditions in the URL and add a popup
In addition to using a *trip*, *marker*, or *link* to specify initial conditions when starting DeepZoom, you can also use `www.deepzoom.com/state?`.  This lets you generate specific views dynamically, including an HTML popup.

https://deepzoom.com/state?lat=47.68&lng=-122.41&zoom=13#pop_html=%3Cb%3EShilshole%20Bay%20Marina%3C%2Fb%3E%3Cbr%3EGuest%20moorage%20on%20G%20dock.%20Call%20ahead%20on%20VHF%2017.&pop_lat=47.6795&pop_lng=-122.4085&pop_width=240&pop_min_zoom=11&pop_radius_nmi=5&pop_close_button=true
{: .notice .copy}

Documentation: [https://deepzoom.com/doc/documents/Deep_Linking.html](https://deepzoom.com/doc/documents/Deep_Linking.html)

### Use a button to select different trips

Change the trip or marker dynamically using a button press.

```
<script >
    let changeSrc = function (src) {
        let iFrame = document.getElementById("theIframe");
        iFrame.src = src;
    }
    changeSrc("https://www.deepzoom.com/trip/4jvmcnf6");
</script>

<button
  onclick="changeSrc('https://www.deepzoom.com/marker/a61cae5ca877eb87218b82fbdaebe599')" > 
  Jump to marker ID: a61cae5ca877eb87218b82fbdaebe599 
</button>
```

### Hoboken to Carnegie Hall

Hey, how do you get from Hoboken to Carnegie Hall?

<div class="dz-embed">
<iframe id="theIframe2"
    loading="lazy"
    title="DeepZoom embedded"
    allow="geolocation; screen-wake-lock; web-share; clipboard-read; clipboard-write; fullscreen"
    src="{{ site.deepzoom_host }}/trip/4gawfsfg">
</iframe>
</div>

### How to Pay for Embedding 

- You can experiment with embedding DeepZoom for free. 
- When you get serious and exceed the free tier, you can add page load credits to your account at:
[https://www.deepzoom.com/embed](https://www.deepzoom.com/embed)





