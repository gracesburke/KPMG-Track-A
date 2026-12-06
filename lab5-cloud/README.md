# Lab 5: Cloud infrastructure test (Milestone 4)

Two virtual machines and an NGINX web server on Google Cloud Compute Engine, in a training account.

![VM instances](vm-instances.png)

![NGINX web server](nginx-web-server.png)

## Business assessment of this configuration

I would recommend this cloud configuration for a small startup because it is easy to do and it's cheap. The estimated cost was about $25.46 per month, which is very cheap, and it took me 20 minutes to deploy two virtual machines and a live web server, which is incredibly efficient. Cost efficiency is something that small startups need to be concerned about, and you only pay for what you use, which reduces costs. If the company expected ten times more customers, I would recommend changing the setup, because this is a small single virtual machine setup that is not built to scale and is not elastic on its own. They would need to run multiple large virtual machines to effectively spread traffic across them. There are tradeoffs between cost, performance, and scalability: a bigger virtual machine performs better but costs more, and an undersized one is definitely cheap but can slow down or fail during a traffic spike, while overbuying capacity also wastes money, so these are all things that startups need to consider. Costs are also not fully predictable, which affects startups because they have limited budgets, so an unexpected bill from extra usage or fees could strain their finances.

For how this applies to WOC, see [the platform comparison](../solution-and-platform).
