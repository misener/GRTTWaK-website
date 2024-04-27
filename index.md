---
layout: default
title: Home
---

<iframe height="480px" width="100%" frameborder="no" scrolling="no" seamless
  src="https://player.simplecast.com/5d1adc08-3e27-4413-88fc-03d5132aa478?dark=false&show=true"></iframe>

Listen in your [favourite podcast app](/podcast/):

<a href="https://podcasts.apple.com/podcast/id890900960?mt=2&at=10lR7u&ct=website_front_page_badge"><img
    src="https://tools.applemediaservices.com/api/badges/listen-on-apple-podcasts/badge/en-us" style="display:inline"
    height="55px"></a> <a href="https://open.spotify.com/show/0tKu6eD6VDfxboZoWd0j6H"><img
    src="/images/spotify-podcast-badge-blk-grn-330x80.svg" height="55px" style="display:inline"></a>

{% comment %}
## <i class="fa fa-heart" aria-hidden="true"></i> Support the show

*Grownups Read Things They Wrote as Kids* is an independent production, supported by people who love it. <a
  href="/support/">Become a patron today</a>.
{% endcomment %}


## Live Events

{% assign upcoming = site.events_upcoming | sort: "show_date" %}

{% if upcoming.size > 0 %}

{% comment %}
Check out a list of <a href="/events/">our upcoming live events</a>!
{% endcomment %}

We have upcoming live events in {% for item in upcoming %}<a href="{{ item.url }}">{{ item.venue.city }}</a>, {% endfor
%} and beyond...

{% else %}

No upcoming events scheduled, but stay tuned. If you'd like a heads-up about upcoming shows, [join the email
newsletter](https://grownupsreadthingstheywroteaskids.com/newsletter/):

{% include newsletter_subscribe.html %}

{% endif %}

{% comment %}
## Video
We post new reader videos **every weekday** on
[Facebook](https://www.facebook.com/pg/grownupsreadthingstheywroteaskids/videos/).

<div class="fb-video" data-href="https://www.facebook.com/grownupsreadthingstheywroteaskids/videos/10154847272218600/"
  data-width="auto" data-show-text="false">
  <blockquote cite="https://www.facebook.com/grownupsreadthingstheywroteaskids/videos/10154847272218600/"
    class="fb-xfbml-parse-ignore"><a
      href="https://www.facebook.com/grownupsreadthingstheywroteaskids/videos/10154847272218600/">&quot;I&#039;m pretty
      sure I missed his lips&quot;</a>
    <p>When Jeanna was 12, she had her first kiss with a boy named Tyler. She may have missed his lips.</p>Posted by <a
      href="https://www.facebook.com/grownupsreadthingstheywroteaskids/">Grownups Read Things They Wrote as Kids</a> on
    Monday, April 24, 2017
  </blockquote>
</div>
{% endcomment %}


{% comment %}
## About

Since 2007, *Grownups Read Things They Wrote as Kids* has invited audiences to remember the good, the bad, and the
awkward parts of growing up. Courageous adults read their childhood and teenage diaries, poetry, short stories, letters
from camp, and much more... out loud in front of an audience. [Learn more...](/about/)
{% endcomment %}