+++
author = "JSON Alexander"
title = "S3 & Cloudfront for Static Sites"
date = "2026-01-04"
description = "Hosting my websites on AWS with Origin Access Control for cost savings, and edge benefits"

tags = [
"aws",
"web-dev",
"cloudfront",
"s3",
]

categories = [
"Development",
"Infrastructure",
]

series = [
"Solutions Architecture",
]
+++


{{< tabs "tab-group-name" >}}

{{< tab "first" >}}
First Tab
{{< /tab >}}

{{< tab "second" >}}
Second Tab
{{< /tab >}}

{{< tab "third" >}}
Third Tab
{{< /tab >}}

{{< /tabs >}}


---

I do not want to host a site from my homelab, I want:

- to host multiple static sites
- no infrastructure babysitting
- wicked fast iteration with GitHub Actions and optional rollbacks
- scalability without redesigning the entire stack later

That immediately pushed me toward static infrastructure.

My familiarity with AWS (and the fact that it's effectively free at this scale) makes S3 the clear answer.

## The Architecture
```
Hugo / Astro  
↓  
GitHub Actions  
↓  
S3 Bucket (private)  
↓  
CloudFront + OAC  
↓  
Custom Domain + HTTPS  
```

---

## The Lifecycle

Current deployment is still manual: build locally, sync the static output to S3, then invalidate CloudFront.

That is good enough for now, but the obvious next step is a GitHub Actions pipeline where pushes to `main` build the site, upload the artifact, and invalidate the cache automatically.

The important part is not that the deployment has many steps. It is that the site is just a static artifact. Once the artifact exists, deployment becomes boring in a good way.

---

## CloudFront Was Surprisingly Cheap

One thing that surprised me after deploying my first static site on S3 came when I read that CloudFront can actually reduce costs instead of increasing them.

I originally assumed adding another AWS service in front of S3 would just introduce more complexity and billing.

I actually learned about this by asking ChatGPT after deploying my first static site:

> "What offerings are free force multipliers within AWS for my static site"

It responded with information about how CloudFront reduces repeated origin hits through caching and request consolidation.

At small scale, that matters a lot.

For a student dev, indie dev, or somebody experimenting with MVPs and side projects, the stack becomes simple and effective.

---

## OAC (Origin Access Control)

OAC refers to a bucket accessibility option that puts CloudFront in front of your website so the S3 endpoint itself cannot be accessed publicly.

For my use case, OAC immediately felt more correct architecturally than exposing the bucket directly.

It also reduces direct origin traffic while giving CloudFront more control over delivery behavior at the edge.

---

## CloudFront Functions

CloudFront Functions became useful much faster than I expected.

I ran into routing issues on one of my Astro sites and needed URL redirect behavior that static hosting alone wasn't solving cleanly.

Functions ended up being an extremely lightweight way to solve the problem. They're essentially lighter lambdas executed on the edge and optimized for super fast request manipulation.

---

## Looking to the Future

What I'm increasingly interested in now is making the workflow modular and reusable.

I'm starting to think more in terms of infra reuse, repeatability, Terraform modules, actions
automation, stronger security (though not a primary concern in static sites), and eventually multi-tenant static infra.

Even at a small scale, the architecture starts to become really compelling once multiple projects begin sharing the same deployment patterns.

Full disclosure, this is naive as I didn't test out other CSPs, so dont take it as gospel. That being said it has been a great experience so far and I plan to at least branch out into cloudflare pages and GCP at some point as well.


Please feel free to drop me a line if there is something I missed, messed up, or an opportunity I'm not taking advantage of and I'll update this!

Here are a few examples:
- [RunMe Production](https://d2wfvfasqpk1oy.cloudfront.net)
- [Cornerstone Home Services](https://dopbj4tv9brm4.cloudfront.net)
- [Paper Weight](https://matthew-mccabe.com)



{{< css.inline >}}

<style>
.canon { background: white; width: 100%; height: auto; }
</style>

{{< /css.inline >}}