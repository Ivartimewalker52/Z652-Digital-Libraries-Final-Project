---
title: About
layout: about
permalink: /about.html
# include CollectionBuilder info at bottom
credits: true
# Edit the markdown on in this file to describe your collection
# Look in _includes/feature for options to easily add features to the page
---

{% include feature/jumbotron.html objectid="https://cdil.lib.uidaho.edu/images/palouse_sm.jpg" %}

{% include feature/nav-menu.html sections="About the Collection;Technical Details;For further research" %}

## About the Collection

This site is generated using [CollectionBuilder-GH](https://collectionbuilding.github.io/gh/), a project to create a free and simple digital collection using [GitHub Pages](https://pages.github.com/) from: 

- a CSV of collection metadata
- a folder of JPG images or PDF documents

The template repository features four objects from the University of Idaho Library's [Digital Collections](https://www.lib.uidaho.edu/digital). 

For full details of creating your own collection site, visit [CollectionBuilder Documentation](https://collectionbuilder.github.io/cb-docs/)!

## Technical Details

Challenge coins within were scanned using a Toshiba e-Studio printer at 600 DPI. For this printer, each side of the coin was scanned and the only available output was PDF. Using an Adobe Photoshop script, I combined each side of the coin into one file, and saved the files as a JPEG with an embedded color profile and lossless compression.

Metadata fields for this project's digital objects can be found on the [Metadata Application Profile page]({{ '/metadata-application-profile.html' | relative_url }}).

## For further research

If you're interested in learning more about challenge coins, please consult this report from the Congressional Research Service.

<iframe src="{{ '/assets/assets/docs/crs-2004-inr-0102_from_1_to_2.pdf' | relative_url }}" title="Congressional Research Service report on challenge coins" width="100%" height="800" style="border: 1px solid #ccc;" loading="lazy"></iframe>

[Open the Congressional Research Service report in a new tab]({{ '/assets/docs/crs-2004-inr-0102_from_1_to_2.pdf' | relative_url }}).
