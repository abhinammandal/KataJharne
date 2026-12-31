# Kata Jharne? (कता झर्ने?)

*A landmark-based public transport guide for Kathmandu Valley*

## 1. Introduction

### 1.1 Project title

**Kata Jharne? (कता झर्ने?)** means “Where do I get off?” I chose this name for a desktop application that will help passengers plan a bus or microbus journey in Kathmandu Valley.

### 1.2 Background and purpose

I often hesitate to take a bus to an unfamiliar part of Kathmandu Valley. I find it hard to remember which routes serve different parts of the city. What worries me most is having to change vehicles. Even if someone tells me where to change, I still wonder which bus to board next and how to tell whether it is going in the right direction.

For example, suppose I have to go to Gangalal Hospital. I might overlook a bus displaying “Budhanilkantha” because I am looking for the name of the hospital. Yet that is the direction I need on Sajha Route 2 from Lagankhel (Sajha Yatayat, n.d.).

I want to check the trip at home or at a terminal before I board. With Kata Jharne, a passenger will select a starting stop and enter a destination. If they enter a landmark, the application will show the stop linked to it. The directions will show which name to look for on the bus and where to get off.

### 1.3 Target audience

**Passengers** will be able to plan a trip without an account. I have in mind a student travelling to a new college, a resident visiting an unfamiliar part of the Valley or a visitor who knows a place by name.

**Administrators** will sign in to maintain the routes, stops and landmarks. For instance, if a bus starts calling at a new stop, an administrator will need to place it between the correct stops on that route.

### 1.4 Aim and objectives

**Aim.** Help passengers decide which service to board, where to change and when to get off, even if they only know the name of the place they are visiting.

#### Technical objectives

- Store the stops for each direction in travel order. Check that a passenger can board before the point where they need to get off on each service.
- Use binary search for an exact stop name in a sorted list and linear search for part of a landmark name. Keep the alphabetical list separate from the order in which a bus visits its stops.
- Use insertion sort to rank journeys by the number of changes and then by the number of stops travelled.

#### Operational objectives

- Let passengers search by stop or landmark. For direct trips and trips with one change, display the service, direction, boarding point and exit stop for each bus.
- Show the stop immediately before the destination. Estimate the total fare only when fare records cover the whole journey.
- Offer instructions in English and Nepali, with a QR code for passengers who want to keep a copy on their phone.
- Let authorised staff add, view, edit and delete routes, stops and landmarks.

### 1.5 Scope and limitations

The first version will work offline on a computer at home or a kiosk at a terminal. I will start with selected Sajha Yatayat routes and add microbus services once I can confirm their stop order. A return trip may follow a different route, so I will store each direction separately.

The application will provide directions before travel. It will not track buses, send live arrival alerts, sell tickets or process payments.

## 2. Problem statement

### 2.1 Overview

A passenger who knows the name of a hospital may still be unable to choose a bus. The name on the front of the bus may be its final destination, several stops beyond the hospital. At a transfer point, several buses may also share the first part of the route.

Sajha Yatayat (n.d.) publishes the stops on its routes in travel order. To plan a change from the list alone, I have to find a stop on both routes and check which stops come after it. In a Kathmandu survey, bus users rated the availability of travel information at stops at 2.15 out of 5 on average (Yadav et al., 2025, Table 2).

Baato Maps already offers guidance for travel by bus, microbus and tempo in Kathmandu Valley (Baato, n.d.). My project focuses on a situation where a passenger wants to check the trip at a terminal, even if they do not have a phone with them.

### 2.2 Detailed problem analysis

#### 2.2.1 Finding the stop for a landmark

**Problem.** Someone might ask for Gangalal Heart Centre without knowing how the stop appears on a route list. An exact search for that name in the list of stops could miss the journey.

**Proposed response.** A landmark record will refer to a saved stop. In my example, entering Gangalal Heart Centre brings up Gangalal Hospital. The passenger can check that match before searching.

#### 2.2.2 Deciding whether a change is necessary

**Problem.** A route serving the starting stop may end before the destination. A second service may cover the rest of the trip.

**Proposed response.** The search will check direct services and connections with one change. A direct option will appear before any option that requires changing buses.

#### 2.2.3 Choosing the next bus

**Problem.** Sajha Routes 1 and 2 both leave Lagankhel and pass through Teaching Hospital. A passenger who recognises that stop could pick either bus. After Narayan Gopal Chowk, Route 1 continues towards Gongabu Bus Park via Basundhara. Route 2 serves Gangalal Hospital on the way to Budhanilkantha (Sajha Yatayat, n.d.).

**Proposed response.** The instructions will name the next service at the transfer point. For this trip they will say, “At Lagankhel, take Route 2 towards Budhanilkantha.”

#### 2.2.4 Checking the direction

**Problem.** Finding two stop names on the same route tells me very little if the bus has already passed the stop I need.

**Proposed response.** The search will check the order of stops on each bus. The first bus must reach the transfer after the passenger boards. The second must reach the destination after the transfer.

#### 2.2.5 Knowing when to get off

**Problem.** The passenger needs to recognise the right stop in time. The final destination printed on the bus may be unfamiliar and may lie well beyond the intended stop.

**Proposed response.** The directions will name the preceding stop as a cue. When the bus reaches Narayan Gopal Chowk, the passenger will know that Gangalal Hospital is the next stop.

#### 2.2.6 Keeping the instructions after leaving a kiosk

**Problem.** After leaving a terminal, a passenger might remember where to change but forget the number or direction of the next bus.

**Proposed response.** The full instructions will remain visible while the passenger reads or writes them down. A passenger with a phone can scan a QR code containing the same directions as text.

## 3. Wireframe design

These sketches show the desktop screens I plan to build in Java Swing. The journey examples follow Sajha Yatayat’s published stop lists (Sajha Yatayat, n.d.). The record IDs, landmark aliases and dashboard totals are examples for the design.

### 3.1 Home and journey search

On a shared terminal, the first thing I would want to see is where to enter my destination. The application will open on the journey form.

- **Starting stop.** A drop-down list limits the starting point to saved stops. A kiosk can open with its own stop already selected.
- **Destination.** The passenger can type a name and check the linked stop below the field before choosing **Find journeys**.
- **Navigation.** A passenger can switch to **Explore routes** or change the language. The separate **Admin login** button keeps sign-in out of the passenger’s way.

![Home screen with the linked stop for Gangalal Heart Centre](wireframes/png/P1-home.png)

*Figure 1. Home screen with the linked stop for Gangalal Heart Centre*

### 3.2 Journey results

A passenger may be willing to stay on the first bus a little longer to change at a familiar stop. I wanted both transfer points to be visible before the passenger opens the full directions.

- **Comparison.** Each row shows the first bus, where to change, the connecting bus and the total number of stops. The two directions appear alongside their route numbers.
- **Selection.** The passenger chooses a row and selects **View details**. The selected row is shaded and its selection circle is filled.
- **Missing fare.** If a fare is missing for either bus, the result will say “Fare unavailable”. Adding only the known fare would give a misleading total.

![Two possible connections from Godawari to Gangalal Hospital](wireframes/png/P2-results.png)

*Figure 2. Two possible connections from Godawari to Gangalal Hospital*

### 3.3 Journey details

This is the screen I would check before getting on the second bus. In the example below I need to look for a bus heading towards Budhanilkantha, even though I am going to Gangalal Hospital.

- **Reading across a row.** The four columns answer where to board, which bus to take, which direction to look for and where to get off.
- **Reading down the table.** Lagankhel is both the end of the first ride and the beginning of the second. Repeating the stop name shows where to change.
- **Preparing to get off.** The line below the transfer instruction names the stop before the hospital. It is a reminder the passenger can read before travelling.

![Journey details with separate columns for direction and exit stop](wireframes/png/P3-journey-details.png)

*Figure 3. Journey details with separate columns for direction and exit stop*

### 3.4 Explore routes

Some passengers already know a route number. They may only want to check whether the bus goes past a particular stop and which stop comes just before it.

- **Route list.** The left side lists the route number, starting point and direction. A passenger can search by number or place.
- **Stop sequence.** Selecting a route displays its stops on the right in the order the bus visits them. This order matters when two routes share several stops.
- **Example.** On Route 2, Teaching Hospital is at position 14, Narayan Gopal Chowk at 15 and Gangalal Hospital at 16. Sorting the stops alphabetically here would hide that sequence.

![Route 2 and its ordered stops towards Budhanilkantha](wireframes/png/P4-explore-routes.png)

*Figure 4. Route 2 and its ordered stops towards Budhanilkantha*

### 3.5 QR code for journey instructions

At home I can leave a journey open on my computer. At a terminal I have to leave the kiosk for the next passenger. The QR code gives me a way to keep the instructions after walking away.

- **Contents.** The code will store the journey instructions as text. A phone that can read the code will not need to open a website to display them.
- **Checking the trip.** The starting stop and destination appear next to the code, so the passenger can check which trip they are saving.
- **Returning to the journey.** Closing this window takes the passenger back to the directions. They can also read or copy those directions without using a phone.

![QR code for the selected Godawari to Gangalal Hospital journey](wireframes/png/D1-journey-qr.png)

*Figure 5. QR code for the selected Godawari to Gangalal Hospital journey*

### 3.6 Administrator login

Looking up a bus and changing its stop list have different consequences. A passenger can search freely. Editing a route affects the directions that other passengers will receive, so the application will ask staff to sign in first.

- **Access.** The **Admin login** button opens a username and password form. The password is hidden unless the administrator chooses **Show password**.
- **Successful sign-in.** An authorised administrator will reach the dashboard and the controls for routes, stops and landmarks.
- **Cancel.** A passenger who opens this form by mistake can return to the journey search without entering any credentials.

![Administrator sign-in from the passenger screen](wireframes/png/A1-sign-in.png)

*Figure 6. Administrator sign-in from the passenger screen*

### 3.7 Administrator dashboard

After adding a route, an administrator needs a quick way to check that the correct route and direction were saved. The dashboard puts the latest entries alongside the record counts.

- **Totals.** The figures for active routes, stops and landmarks will come from the local records when the screen opens. Selecting a category will open its list.
- **Recent entries.** A queue will hold the five most recent route IDs. Adding a sixth will remove the oldest ID from the queue. The route itself will stay in the route list.
- **Undo last edit.** I plan to keep the previous version of each edited record on a stack. Undo will reverse the most recent edit first.
- **Sign out.** Staff can return the terminal to passenger use when they finish.

![Dashboard with sample record counts and five recent routes](wireframes/png/A2-dashboard.png)

*Figure 7. Dashboard with sample record counts and five recent routes*

### 3.8 Route management

The position of a stop affects the instructions that passengers receive. If I placed Gangalal Hospital before Narayan Gopal Chowk by mistake, the reminder on the journey details screen would also be wrong.

- **Find a route.** Staff can search by route name or ID, select a row and check its direction before editing.
- **Set the order.** The editor has controls to add, remove and reposition stops. The administrator can check the sequence before saving.
- **Fare and status.** The administrator can mark a service as active or inactive. A blank fare means the amount is unknown. It must not be treated as a free ride.

![Editing the direction and stop order of Sajha Route 2](wireframes/png/A3-routes.png)

*Figure 8. Editing the direction and stop order of Sajha Route 2*

### 3.9 Stop management

The same stop can appear on several routes and can serve more than one landmark. If an administrator corrects its spelling, the existing links should continue to work.

- **Stop identity.** In the example, Lagankhel has the ID **ST-009**. The name can be edited while the ID stays fixed. Routes and landmarks will refer to that ID.
- **Linked records.** The editor lists routes using the selected stop and counts the landmarks linked to it. Staff can check the effect of a change before saving.
- **Deletion.** A stop still used by a route or landmark cannot be deleted. Section 3.11 shows the message the administrator will receive.

![Stop record for Lagankhel and the records that depend on it](wireframes/png/A4-stops.png)

*Figure 9. Stop record for Lagankhel and the records that depend on it*

### 3.10 Landmark management

The editor links a familiar name to a saved stop. Both hospital names below refer to the same stop, so either name can lead to the same journey.

![The link between a landmark name and a stop](wireframes/png/A5-landmarks.png)

*Figure 10. The link between a landmark name and a stop*

To add another name, staff must enter the landmark and choose an existing stop. The form shows which information is still missing.

![Adding a landmark to the list](wireframes/png/S6-add-landmark.png)

*Figure 11. Adding a landmark to the list*

### 3.11 Validation and confirmation screens

If the destination is empty, a message appears below the field. The passenger can enter the missing name without selecting Godawari again.

![Missing destination with the starting stop preserved](wireframes/png/S1-missing-destination.png)

*Figure 12. Missing destination with the starting stop preserved*

A return service may be missing from the saved routes. The passenger can edit the search or browse other services. A missing result does not rule out a bus elsewhere.

![No direct journey or one-change connection in the stored direction](wireframes/png/S2-no-journey.png)

*Figure 13. No direct journey or one-change connection in the stored direction*

#### Deleting a landmark or a stop

Deleting “Gangalal Heart Centre” removes a search name. The confirmation identifies it and explains that the hospital stop and its routes will remain.

![Confirmation before removing a landmark name](wireframes/png/D2-confirm-delete.png)

*Figure 14. Confirmation before removing a landmark name*

Deleting Lagankhel would affect six example routes and two landmarks. The application will block deletion until staff update those links.

![A stop that cannot be removed while other records use it](wireframes/png/S5-stop-in-use.png)

*Figure 15. A stop that cannot be removed while other records use it*

### 3.12 Alternative journeys and language options

Starting at Lagankhel removes the need for Route 3. One row is sufficient to show the direct journey, including the direction and exit stop.

![A direct journey from Lagankhel to Gangalal Hospital](wireframes/png/S4-direct-trip.png)

*Figure 16. A direct journey from Lagankhel to Gangalal Hospital*

If a passenger starting in Godawari chooses Jawalakhel, the first ride lasts two stops longer. The second ride is two stops shorter.

![The alternative transfer at Jawalakhel](wireframes/png/S8-second-transfer.png)

*Figure 17. The alternative transfer at Jawalakhel*

#### Changing the language and starting again

Switching to Nepali keeps the selected journey. The passenger can still find the same two services, the transfer at Lagankhel and the hospital stop.

![Directions for the same journey in Nepali](wireframes/png/S3-nepali.png)

*Figure 18. Directions for the same journey in Nepali*

On a shared kiosk, **Start over** clears the previous trip. The next passenger can choose a starting stop and enter a new destination.

![A fresh search after clearing the previous journey](wireframes/png/S7-fresh-search.png)

*Figure 19. A fresh search after clearing the previous journey*

### 3.13 Passenger and administrator flows

A landmark search includes one extra check before the route search. The passenger can see which stop the application has matched to the landmark.

![Passenger flow from destination entry to directions](flows/passenger.png)

*Figure 20. Passenger flow from destination entry to directions*

Staff must sign in before making changes. The actions below distinguish a record that needs a correction from one that cannot be deleted.

![Administrator flow for adding, editing and deleting records](flows/administrator.png)

*Figure 21. Administrator flow for adding, editing and deleting records*

### 3.14 Worked journey from Godawari to Gangalal Hospital

I used the published stop lists (Sajha Yatayat, n.d.) to work out why the two journeys in Figure 2 cover the same number of stops.

#### Finding a connection

The passenger enters Gangalal Heart Centre. Its landmark record points to Gangalal Hospital. In this example, none of the saved services goes directly from Godawari to that stop.

Route 3 towards Ratnapark reaches Lagankhel and then Jawalakhel after leaving Godawari. Both are on Route 2 towards Budhanilkantha before Gangalal Hospital. Either stop can therefore serve as the transfer.

#### Counting stops

I count from the first stop after boarding to the stop where the passenger gets off. Lagankhel counts once when the passenger arrives on Route 3. Boarding Route 2 there does not add another stop.

*Table 1. Comparison of the two transfer points in Figure 2*

| Change at | Route 3 | Route 2 | Changes | Total stops |
| --- | ---: | ---: | ---: | ---: |
| Lagankhel | 8 stops | 15 stops | 1 | 8 + 15 = 23 |
| Jawalakhel | 10 stops | 13 stops | 1 | 10 + 13 = 23 |

Both journeys require one change and cover 23 stops. The two options have equal priority. Without travel times, I cannot say which one is quicker.

#### If the passenger selects Lagankhel

Board Route 3 towards Ratnapark at Godawari. Get off at Lagankhel and take Route 2 towards Budhanilkantha. When you reach Narayan Gopal Chowk, get ready to get off. Gangalal Hospital is the next stop.

## References

Baato (n.d.) *[Baato Maps](https://baato.io/baato-maps)*. Public transport section. Accessed 30 December 2026.

Sajha Yatayat (n.d.) *[Intracity Express](https://sajhayatayat.com.np/short-routes/)*. Routes 1, 2 and 3. Accessed 30 December 2026.

Yadav, R.K., Gupta, A., Choudhary, P. and Parida, M. (2025) ‘[Service quality and personal attitudes as predictors of overall satisfaction with public buses: A case study in Kathmandu, Nepal](https://doi.org/10.1177/03611981241257256)’, *Transportation Research Record*, 2679(1), pp. 1785–1801.
