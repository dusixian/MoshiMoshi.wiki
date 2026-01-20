# MoshiMoshi
_A voice-first reservation assistant for Japanese restaurants_


## 1. Problem Definition
Many traditional Japanese restaurants, especially omakase and kaiseki-style dining, require reservations to be made by phone and in Japanese.

For non-Japanese speakers, this creates a significant barrier:
* Online booking options are rare or unavailable
* Phone conversations require language fluency and cultural etiquette
* Walk-ins are often not accepted

As a result, international visitors are frequently unable to access these restaurants, even when seats are available. The difficulty is not demand, but the reservation process itself.

## 2. Our solution
<img src="https://github.com/dusixian/MoshiMoshi/blob/main/logo.png"
     alt="MoshiMoshi logo"
     width="150"
     align="right" />

MoshiMoshi is an AI-powered voice assistant that places restaurant reservation phone calls in Japanese on behalf of users.

Users provide basic reservation details through a simple interface. MoshiMoshi then calls the restaurant, conducts the reservation conversation in natural, polite Japanese, and reports the outcome back to the user.

The app is designed to adapt to existing restaurant workflows rather than replace them. Restaurants receive a normal phone call and interact as they always have. No new systems, training, or onboarding required.

## 3. Features
### 3.1 Simple Reservation Input

* Users enter required details such as date, time, party size, and name

* No Japanese language ability required

* Minimal steps to submit a request

### 3.2 Voice-Based Reservation Calls

* Automatically places phone calls to restaurants

* Speaks culturally appropriate, polite Japanese

* Handles common back-and-forth questions and confirmations

### 3.3 Clear Reservation Outcomes

* Users receive a clear result after each call:

    * Reservation confirmed

    * Reservation unavailable

    * Additional information required

* Each result includes a brief explanation of what occurred during the call

### 3.4 Retry and Failure Handling

* Retries calls when lines are busy

* Gracefully handles rejections or unavailable times

* Avoids excessive or disruptive calling behavior

