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

## 2. Problem Statement

### 2.1 Choosing the right bus at a transfer

“Change at Lagankhel” tells a passenger where to get off the first bus. It leaves two questions unanswered. Which bus should they board next? Which direction should it be heading?

Consider the journey to Gangalal Hospital from Section 1.2. Sajha Yatayat’s Routes 1 and 2 both start at Lagankhel and pass through Teaching Hospital. After Narayan Gopal Chowk, Route 1 continues towards Gongabu Bus Park via Basundhara, while Route 2 continues towards Budhanilkantha via Gangalal Hospital (Sajha Yatayat, n.d.). A passenger who recognises only the shared stops could board the wrong bus and have to change again.

### 2.2 Existing travel information

Sajha Yatayat lists stops in travel order for each route. To work out the connection using that list alone, a passenger must compare routes and check that the second bus reaches the destination after the transfer point. This is harder when the passenger knows a landmark but is unsure which stop serves it.

Passengers may also have difficulty finding information once they reach a stop. In a Kathmandu survey, bus users gave the availability of travel information at stops an average rating of 2.15 out of 5 (Yadav et al., 2025, Table 2).

Baato Maps already offers guidance on which bus, microbus or tempo to take in Kathmandu Valley (Baato, n.d.). My project focuses on passengers who want to check a connection at a terminal without having to compare route lists or use a personal device.

### 2.3 Proposed approach

Kata Jharne will let passengers enter a landmark or stop on a desktop computer or public kiosk. For a journey with one change, the first bus must reach the transfer stop after the passenger boards, and the second must reach the destination after the transfer. It will show the transfer point, the next service and its direction together.

For the example above, the passenger would see “At Lagankhel, take Route 2 towards Budhanilkantha. After Narayan Gopal Chowk, get off at Gangalal Hospital.” The passenger can read the full instructions on screen or scan a QR code to keep a copy.

## 3. Wireframes

## References

Baato (n.d.) *[Baato Maps](https://baato.io/baato-maps)*. Public transport section. Accessed 30 December 2026.

Sajha Yatayat (n.d.) *[Intracity Express](https://sajhayatayat.com.np/short-routes/)*. Routes 1, 2 and 3. Accessed 30 December 2026.

Yadav, R.K., Gupta, A., Choudhary, P. and Parida, M. (2025) ‘[Service quality and personal attitudes as predictors of overall satisfaction with public buses: A case study in Kathmandu, Nepal](https://doi.org/10.1177/03611981241257256)’, *Transportation Research Record*, 2679(1), pp. 1785–1801.
