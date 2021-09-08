## Adding/replacing embedded videos

We have a video embed on the homepage as of 9/8/21 in code here <a href="https://github.com/cagov/digital.ca.gov/blob/main/pages/index.html#L31">https://github.com/cagov/digital.ca.gov/blob/main/pages/index.html#L31</a> this code:

```
<div class="videoWrapper">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/sGRhmDdM3DU" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>
```

adds a videoWrapper element around the iframe code provided by the youtube embed tool in order to make it behave responsibly.