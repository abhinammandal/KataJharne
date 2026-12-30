# Kata Jharne? (कता झर्ने?)

## 1. Introduction

### 1.1 Project background

I often hesitate to take a bus to an unfamiliar part of Kathmandu Valley. I find it hard to remember which routes serve different parts of the city. What worries me most is having to change vehicles. Even if someone tells me where to change, I still wonder which bus to board next and how to tell whether it is going in the right direction.

I chose the name **Kata Jharne? (कता झर्ने?)** for my project. It means “Where do I get off?” A passenger may know the name of a college or hospital without knowing which stop serves it. My proposed desktop application will use these landmarks to help passengers plan bus and microbus journeys.

### 1.2 Purpose of the system

**Passengers** will be able to plan a journey before leaving home or boarding a vehicle at a terminal. They will choose a starting stop and enter a destination. If they enter a landmark, the application will look up the stop linked to it before checking the available routes.

Consider a passenger travelling from Godawari to Gangalal Hospital. [Sajha Yatayat’s published routes](https://sajhayatayat.com.np/short-routes/) suggest one possible connection. The passenger could take Route 3 towards Ratnapark, change at Lagankhel and board Route 2 towards Budhanilkantha. Here, Budhanilkantha tells the passenger which direction to look for, while Gangalal Hospital tells them where to get off.

### 1.3 Target audience

**Passengers** will be able to use the application without an account. The intended users include students learning their way around the Valley, residents travelling outside their usual routes, occasional passengers and tourists from Nepal and abroad.

**Administrators** will sign in to maintain the travel information. For example, if a bus starts serving a new stop, an administrator can add it at the correct position in the route.

### 1.4 Aim and objectives

#### 1.4.1 Aim

The aim is to help passengers travel more confidently by making it clear which service to board, where to change vehicles and when to get off.

#### 1.4.2 Objectives

1. Let passengers search for a destination by stop name or by a landmark linked to a stop.
2. Find direct journeys and journeys requiring one change by checking the order of stops on each service.
3. Show the service name or route number, its direction and where to board and get off for each part of the journey.
4. Identify the stop immediately before the destination so passengers know when to prepare to get off.
5. Estimate the total fare when reliable fare records cover every part of the journey.
6. Provide passenger instructions in English and Nepali.
7. Generate a QR code containing the instructions so passengers can take them away from a kiosk on their phones.
8. Allow authorised administrators to add, view, update and delete route, stop and landmark records.
9. Use binary search for exact stop names in a sorted list, linear search for partial landmark names and insertion sort to rank journeys by changes, then by stops travelled.

### 1.5 Scope of the system

The first version will run offline on personal computers and public information kiosks. It will cover selected routes in Kathmandu Valley, starting with those published by Sajha Yatayat. I will add microbus routes as I confirm their stop sequences. I will record each direction separately because a return service may follow a different route.

If a journey requires more than one change or falls outside the stored routes, the application will explain that it found no match within its coverage. If a fare record is missing, passengers will still see the journey with the estimate marked “Fare unavailable”.

Passengers will receive the instructions before travelling. Live vehicle tracking, automatic arrival alerts, ticket booking and online payments are outside the scope of the first version.
