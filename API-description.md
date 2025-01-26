# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

CohesionAPI is a unified API that serves as middleware for various publicly available LLMs. It is a platform that helps users connect to different LLMs using their credentials in one central place. By providing access to multiple LLMs through a single API, all you need to do is understand how CohesionAPI works, and let it handle the API for the LLM you're interested in. Need content summarized? Use CohesionAPI. Need to generate an image? Use CohesionAPI. In this ever-changing world of LLMs, all you need to focus on is one API and schema, and the rest is taken care of for you. The API can be integrated into any system, depending on the use case.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

A consumer can use CohesionAPI to retrieve generative data from different Large Language Models. The user has access to a list of endpoints, and each endpoint resource is responsible for selecting a model, generating an input task for that model, and then sending it to the selected LLM to perform the task and return the output back to the consumer for processing.

A consumer of CohesionAPI must have access to the service with a valid authentication object. There are rate limits in place, and the system communicates with various external services. The models can be used to generate images, generate text, summarize text, or perform any number of tasks supported by these LLMs.

The consumer will interact with a unified system responsible for transforming the user input into a format accepted by the LLM. To understand the basic premise, please refer to the points below and the diagram to understand what CohesionAPI stands for:
1. A CONSUMER makes a request to an ENDPOINT.
2. The user’s AUTHENTICATION is checked. If it fails, the request is denied; otherwise, it proceeds.
3. If valid, the RATE LIMIT is checked. If the limit is consumed, access is denied; otherwise, it proceeds.
4. The ENDPOINT identifies the LLM_MODEL.
5. The TASK input is then generated for the LLM_MODEL.
6. A request is made to the external LLM_MODEL.
7. The OUTPUT is consumed from the LLM_MODEL.
8. The OUTPUT is processed by the system.
9. The OUTPUT is sent back to the consumer of CohesionAPI.
![CohesionAPI System Design](https://drive.google.com/file/d/1uGikiisE0SVQqx_li28WQ8r1IX2VNqOn/view?usp=sharing)

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---
There could be thousands of different use cases that one could implement with a unified API, depending on its capabilities. Below are examples of how the API can be used for both a client and a service.

**Client using CohesionAPI**: A developer who wants to build a coding companion as a personal project that generates code snippets and explains different concepts. For this use case, the developer can use CohesionAPI to connect to multiple LLMs. This reduces the complexity of writing and handling code for each LLM separately; the developer only needs to understand the CohesionAPI and can then build a great chatbot to receive coding guidance from different LLMs

**Service using CohesionAPI:** Let's assume a SaaS CRM and Email Marketing tool in which the end-users interact with their customers and send different emails based on their active campaigns. The CRM tool could use CohesionAPI to analyze customer data for their end-users and provide recommendations to help them win over their customers, or, just give an overall health score for each customer. This would give end-users a clearer picture of their business. Similarly, in this case, the CRM tool only needs to know the type of activity to be performed and pick the right endpoint, and CohesionAPI handles the rest. This is an example of a service using such a tool behind the scenes to help their actual end-users make the right business decisions.

---

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



[Merge.dev](https://www.merge.dev/) is the biggest example of unified APIs in the SaaS integrations space. It is a developer-first product that provides a unified API for a wide range of SaaS platforms, including CRMs, HRMs, ATS, and other similar verticals. Merge offers standard schemas for different objects across these platforms, allowing developers to communicate with APIs like Salesforce, HubSpot, and Mailchimp. Developers only need to learn Merge's API, as Merge normalizes the data structures for both incoming and outgoing data across these apps. It handles the breakdown of the data schema and transforms it into a structure accepted by each API. You only need to focus on one API, and Merge takes care of the rest. Additionally, Merge provides a unified method for managing authentication across various applications used in SaaS integrations. Another feature is the ability to get real-time data by setting up webhooks. Merge is a classic example of a REST API, backed by comprehensive documentation for the different objects supported by applications across various SaaS verticals and their APIs.

A real-world example of a company using Merge could be [Thryv](https://www.thryv.com/). Thryv uses Merge to provide a handful of integrations within their [app marketplace](https://www.thryv.com/marketplace/#popular-apps), which are then used by their users to sync data with different SaaS applications. It allows users to sync their contacts between QuickBooks Online, along with other examples as well.

---

## Use of AI

---

ChatGPT was used to fix grammatical errors and basic formatting. The prompt used was: "Fix the grammar of the provided text without changing the overall tone of the text." This prompt was followed by the actual content that needed to be corrected.

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Research and Documentation|Jalal Ghaffar|4.5 Hours| 
|Research and Project Setup|Hidayat Ur Rehman|4.5 Hours| 