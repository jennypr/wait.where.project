# wait.where.project
A location-based waiting planner for New York City using TimeFit.

Technical Design Document



**WaitWhere – Technical Design Document (TDD)**

**1. Project Overview**

WaitWhere is an application idea that helps people find places to spend their free time in New York City between classes, work, appointments or other activities. The application takes into consideration the user's location, next destination, available time, budget and preferences.

**2. What Is the Problem?**

Living in New York City, we often find ourselves with some free time between our daily activities without knowing where to go. There are many public spaces available in the city, but we do not always know where they are or whether we can access them.

**3. Why Is This a Problem?**

People often end up spending money at coffee shops or restaurants just to have somewhere to sit. Others may have to wait outside, even when the weather is bad. Finding a suitable place can also take time, especially when someone needs to be somewhere else soon.

**4. Who Does It Affect?**

This problem affects college students, commuters, employees, tourists and people who are on a limited budget.

As a student who also works, I have experienced this myself. Sometimes I have an hour between my classes and work, but going home is not an option. Having a place where I can sit, study or simply relax without spending money would be very helpful.

**5. Proposed Solution**

My idea is to create an application that recommends places based on how much time a person has before their next activity.

These places could include public libraries, indoor gardens, public atriums and other accessible seating areas.

The application would help users find a place that is convenient, affordable and close to their next destination.

**6. How the Application Works**

The user enters the following information:

- Current location
- Next destination
- Available time
- Budget
- Indoor or outdoor preference

The application checks the available locations, their opening hours, cost and walking distance. It then calculates how much time the user can actually spend at each location and recommends the best option.

**7. The TimeFit Algorithm**

I created a scoring method called TimeFit. Its purpose is to calculate what percentage of the user's available time can actually be spent at a location.

Usable Time = Available Time − Walking Time to Location − Walking Time to Destination − Safety Buffer

TimeFit = (Usable Time / Available Time) × 100

For example, if someone has 60 minutes available, needs 8 minutes to walk to a location, 12 minutes to reach their next destination and an additional 5 minutes as a safety buffer:

Usable Time = 60 − 8 − 12 − 5 = 35 minutes

TimeFit = (35 / 60) × 100 = 58.3%

The user would have 35 minutes to spend at that location.

**8. Pseudocode**

    START

    INPUT location, destination
    INPUT time, budget, preferences
    SET bestScore = -1

    WHILE time <= 0 OR budget < 0
        INPUT time, budget
    END WHILE

    FOR each place
        CALCULATE usableTime
        CALCULATE detour

        IF place meets requirements
            CALCULATE timeFit

            IF timeFit > bestScore
                bestScore = timeFit
                bestPlace = place
            END IF

        END IF
    END FOR

    IF bestScore >= 0
        DISPLAY bestPlace, bestScore
        DISPLAY departure time
    ELSE
        DISPLAY "No suitable place"
    END IF

    END

**9. Connection to C++**

For this project, I applied programming concepts that we learned in MAC 101, such as:

- Variables and data types
- Input and output
- Arithmetic operations
- Logical operators
- If and else statements
- While loops
- For loops

These concepts can be used to collect information from the user, perform calculations and compare different locations.

**10. Data Sources**

The application could use information from NYC Open Data, public library directories and the NYC database of privately owned public spaces. Mapping services could also be used to calculate walking distances and travel times.

**11. Limitations**

Some locations may change their opening hours or access rules. Walking times may not always be accurate, and the application may not know whether seating is available.

For the initial version, I would use a small number of locations and simulated data.

**12. Future Development**

I would like to develop a working prototype, connect it to actual mapping services and eventually turn it into a mobile application.

My goal is to help people make better use of their free time and discover places in New York City that they might not otherwise know about.
