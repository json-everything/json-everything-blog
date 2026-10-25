---
# the default layout is 'page'
icon: fas fa-hand-holding-usd
order: 4
---

Greg accepts financial support via GitHub Sponsors which encourages him to work on his projects more consistently and give back to the open source community at large, outside of the 9-5 of employment.  You can view his [sponsorship profile](https://github.com/sponsors/gregsdennis) for more information.  All support is welcome and greatly appreciated.

### Current sponsors

The following kind individuals and organizations currently support Greg:

<div class="sponsors" markdown=1>

{% for sponsor in site.data.sponsors -%}
[![@{{ sponsor.login }}]({{ sponsor.avatarUrl }})](https://github.com/{{ sponsor.login }})
{% endfor %}

</div>
