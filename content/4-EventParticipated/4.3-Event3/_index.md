---
title: "Event 3"
date: 2026-07-25
weight: 1
chapter: false
pre: " <b> 4.3. </b> "
---

# Event Summary Report – Meetup / Community Day (25/07/2026)

## Event Purpose

The meetup focused on sharing journeys and products from teams that joined a hackathon / Agentic AI Build Week (AABW). Each team explained how they chose a problem, built an MVP under time pressure, and what they learned from the process.

Main goals:
- Learn how to approach a hackathon from idea to demo
- See how teams combine AI + AWS for real problems
- Take practical lessons on teamwork, scope, and preparation

---

## Key Content by Team

### 1. Team 3KA – Hackathon Journey & S.H.E.P.H.E.R.D

The team shared a 24-hour journey: signup, building under pressure, demo day, and final reflections.

**Project:** S.H.E.P.H.E.R.D  
Smart Human-flow Evaluation, Prediction, Hazard Detection, Response, and Dispatch

**Problem:** Venue staff must monitor entrances, queues, and crowd density across multiple areas at the same time. Manual monitoring is slow, hard to scale, and easy to miss incidents.

**Solution direction:**
- Analyze live camera footage
- Detect and track people (YOLO + ByteTrack)
- Estimate density and queue conditions
- Detect early congestion signals
- Monitoring dashboard + Agentic AI support for operators

**Main tech:** YOLO, ByteTrack, Amazon SageMaker, Amazon Bedrock AgentCore, React dashboard

**Team takeaways:**
- Showing up is already half the battle
- Small finished work beats big unfinished ideas
- People you meet matter as much as the prize

### 2. Team Signal Scout

**Problem:** Detect early signals of corporate strategic change from scattered sources.

**Value delivered:**
- Connect scattered signals into a clear story
- Support every conclusion with evidence
- Help teams decide Maintain / Adapt / Accelerate

**Target users:** corporate strategy, risk management, competitive intelligence

**Notable point:** the team estimated cost in detail (Bedrock, AgentCore, Amplify, DynamoDB, etc.) and also proposed a more cost-efficient architecture.

### 3. Team Plan V – SA Professional Native App

**Problem:** Solution Architects are often forced into very short timelines when clients request AI system design urgently (requirements → architecture → diagrams → cost estimate).

**Solution:** an AI Native App that helps SAs:
- Analyze natural-language requirements
- Draft high-level architecture options
- Generate diagrams (Draw.io / AWS icons)
- Produce directional AWS cost estimates (ap-southeast-1)
- Refine iteratively through a chat sidebar

**Impact:**
- Before: read BRDs manually, start from a blank page, estimate cost by experience
- After: upload + chat → quick requirements catalogue, a first draft to react to, cost estimate alongside architecture

### 4. Team OneTeam – KFC Bot Agent

The team shared their award-winning AABW project: a multi-channel conversational ordering agent.

**Problem:** Ordering through chat is not simple. AI must understand items, quantities, variants, vouchers, and cart state. Mistakes become real money problems. The McDonald’s AI drive-thru case was used as a real-world reference.

**Product:** KFC Bot Agent  
Order directly inside chat (Zalo / Messenger…), without switching apps or creating a new account.

**How it works (Agent, not just chatbot):**
1. Understand ordering intent
2. Plan required steps
3. Call tools / trusted business data
4. Update cart and apply promotions
5. Verify against the real cart before confirmation

**Numbers mentioned by the team:**
- ~$0.006 per order
- About $88/month infrastructure (Bedrock is the largest share)
- End-to-end latency around 3–5 seconds

---

## Key Takeaways

1. **Hackathons train scope and teamwork**  
   A complete small feature with a working demo is usually better than a large unfinished idea.

2. **Agentic AI is already used for real problems**  
   From crowd monitoring and corporate signal analysis to SA assistance and multi-channel ordering.

3. **Preparation matters**  
   Clear goals, clear roles, ready toolkits, and a demo plan reduce chaos during the 24 hours.

4. **Cost and architecture should be considered early**  
   Some teams estimated cost and optimized architecture even at the prototype stage.

---

## Personal Application

- In group projects: define “done” early and assign roles clearly.
- Prioritize a working main flow before adding extra features.
- When using AI/AWS: track cost and latency early, not only near demo time.
- Practice telling a product story in 3 minutes: problem → solution → demo → impact.

---

## Overall Impression

The session felt close to students because teams spoke honestly about pressure, mistakes, lack of sleep, and funny failures during the hackathon. At the same time, it showed how AI + AWS can be applied to concrete problems, not only technology demos.

## Event Photos

![event image](4c2ecdd0-367b-426a-bd6f-b8e7db23d3f4.jpg) 
![event image](8e2167de-8e4e-485d-b1c8-4bd0e8b5ba2e.jpg) 
![event image](65bc9c7b-808f-4d80-a084-d6ca5800788f.jpg) 
![event image](a4cd0a2d-a6d4-4bc6-9498-a7a118407900.jpg) 
![event image](eeffc3d4-25ef-4abd-bb85-64a8fa4bc537.jpg)