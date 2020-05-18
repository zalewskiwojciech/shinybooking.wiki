<b> The Plan

For the purpose of planning, the obvious choice was Azure Boards as allows a good level of control over your project, show who does what in next sprint, and has some Dashboarding options to display team’s burn rate. Not to mention it’s been integrated into the MS environment.

We started off first with list of user stories. These need to be short and descriptive, but exhaustive narratives, needed to get things going in agile methodology. Few examples below 

<IMG  src="https://lh5.googleusercontent.com/E5LdD0PdPP-L1om8MhAXSi6XhwYOfBVCSdeXe28VlG4c1Uu7rsjU9sA09K86IXFSvNFJa9MEIzD9ERcbMicXFPUTHOM2oZoioxYyYDn_dkBKtLvQjp7spncOjynnSuzRQa0AqyDC"  width="301"  height="342" style="margin-left:0px;margin-top:0px"/>


Having listed over 40 of user stories, corresponding to the functionalities of the app, the next thing to do was to prioritize the user stories in logical order.
get the Idea how many and what pages there will be in the service, and how they will look like (26)
have a barebone server with core functionalities up and running (34)
have a UML representing the data structure of the whole project (40)

<IMG  src="https://lh4.googleusercontent.com/q33-NZiM21bRogEkRTqBTBuhXPOuKaQLumCWhDJIHb52-i1bkbXhyQvsWz0YEbzmrSSMM8F5lWVDf7SyeJMQSs1AW2IfDXb1zX28h9cB7eCIdvAQilXfkBZsap2shSgWVaFD1XLm"  width="602"  height="277" style="margin-left:0px;margin-top:0px"/>

<b>Mocking

The mocks, or the concept ‘storyboards’ for the pages can be done in any form. A piece of paper will do, although for the sake of teamwork it is a good idea to use a tool like Balsamiq. Its functionalities are exhaustive and good enough for the job. The boards need to satisfy following qualities:
Clearly present contents of the page
Clearly present the functionalities available on the page
Indicate items important for UX 

The complete set of the mocks for the projects can be found here in the Mock/Storyboards section of this project Wiki.

It is a good idea to have these, even if one considers to be more back-end focused person, just to get the sense of what is the end product. It also gives the team sense of solid objective, not just pure abstract

<b> The UML

This is where we needed to be a bit more flexible on the requirements. What we had in mind initially, was a complete UML of the whole data structure. Having burnt few hours over this topic, we turned for step by step approach, and planned only the elements essential to the result of planned work.We had to focus on achievable goal, and not to swamp in endless discussions on how things will be in a month or so. Therefore, the scope of UML was limited only to the elements related to goal for the next sprint - display of a list of rooms, on a web page. After some heavy tweaking, we ended up having this:

<IMG  src="https://lh6.googleusercontent.com/_rpKjx9Kr8HhqWVbQUYZfcyOnbdpVJgCFLa1DWJs1FvVt4-HGEZidNcNhVK8ZUu3jk4x_7VuTTH0JAX_rp1aACFIiOeL1YFeaThKKaJ5W02L-xXSpDE-8Pp2dOOHk4KPX3bgQcbu"  width="602"  height="340" style="margin-left:0px;margin-top:0px"/>

Meaning we would have a Room Class Model, referenced to:
many possible Equipments (amenities) attached via RoomEquipment Switch Table, related as many to many,
RoomAddress Class separated from Room, as it contains a lot of information 
Photo Class with indication of main photo of a room, whereas the Room can have many photos (via IList)

More data rules and annotations are discussed later.

Not exactly very complex schema, although it is a result of few hours of putting KISS rule in practise. 

<b> The Server

This part was actually the quickest of all so far thanks to asp.net framework being boxed as all-in-one solution. When a project is created, all of the prerequisites are there, including the blows and whistles of Identity (Registration, Login). Although there would be tons of work to be done with it, setting up a project satisfied the requirements of being able to navigate to a homepage, although it did not display anything relevant at this point.

<b>Sprint 1 9-13 March 2020 (Prep Work) Conclusions

Completing the prep work did not involve much delivery as it was a setup time. We were more focused on getting around things and settling in with new tools rather than actual delivery. There was also a Force Major surprise coming to us, and the World too.

Since the COVID-19 virus spread, Polish authorities decided on lockdown of educational facilities on 12 March 2020, meaning we had to switch to 100% remote work in few hours. And that was in the middle of the sprint. Surprisingly, we found using Discord and google meet very productive, although requiring far more discipline and focus than regular, face-to-face office work. One week later into remote model, we found ourselves as equally engaged as before. The major change is we felt: we had made better use of the time. We felt more productive too.

As for some other conclusions:

- Always have someone to act like a Scrum Master, even with 2 people on the team. Bad luck for the person in charge, but its a function, so you can rotate it.
Never have an orphan User Story or Task, like below. It is a father of all antipatterns.

<SPAN style="border:none;width:234px;height:212px"><IMG  src="https://lh5.googleusercontent.com/RJDzti7r4e3LgiRuxasSY2GD04pfuODqFrU9Pbs4ng2-YHBn9-UAMFWcY_Qv4eaManIJxpOhM9LGcru_Iyu7_u3X_hmsmkq6uX4ZJ1rdd5M5m4oTMPlPGf8iI8Avf6AuXVplQDZQ"  width="234"  height="212" style="margin-left:0px;margin-top:0px"/>

- Give the Sprint a title so everyone on the Team know what they are doing. Iteration x does not mean anything, and no one will attach to it. Azure is flexible enough to allow this customization, so use it. Know what you do.

<IMG  src="https://lh5.googleusercontent.com/yQLWGJs8edGOnsovYfTtaOKboICcKV8Gwtt2ewG59vUM3RGUqBC4woMZsComJnZPorH-7VweR1S5Zq4I89Hy7I9mMiPlNMgUEGxGdLMuwC_RFgwtXN7C-IcNS1X1RPr0tI23JR8S"  width="396"  height="166" style="margin-left:0px;margin-top:0px"/>

- Capture all the time spent on regular activities like standups, preparations for demo, communication and so on. It helps a lot to keep track on time, which is always at premium.

<IMG  src="https://lh3.googleusercontent.com/LNueSasxDz7owqJj4v8fOgIUkwuNSChXU2o8lXFPSRxJGxkzcvz5zcTU0dIVXyOH9gled7Z4rUaYpX6Cb9WnbvhztWCBpqHTfeuJSt6yYo6bj2Nwic1despsyjtuna8Y_fHXYbn8"  width="257"  height="299" style="margin-left:0px;margin-top:0px"/>

- For items that require research, reading or other personal effort, track it by  individual tasks assigned to each team member:

<IMG  src="https://lh6.googleusercontent.com/3jdI2kOLJcuPav1fDkxZ6k-IK-6KRqBe6m3ngL40E14_RfWzpp0r8dOj5alPVOUWKd9lhKqwOh1_BbuF-8VwJ-cJ8HL3K4IQcD6ZGr4f3VErSmb1Lg9VNv7nPNkEjrjMjr8VOviv"  width="420"  height="332" style="margin-left:0px;margin-top:0px"/>

- For items that are expected to roll over from one iteration to another, our best approach is to isolate as many tasks as you can, for current sprint. Alternatively you can wrap them up and push forward as a snowball. A snowball of tasks saves time now, but can cause issues in future. Like: insane effort you&rsquo;d not expect. Obviously, there are many people with years of experience who practise the contrary and would provide testimonials to prove otherwise. We respect it, and have reverence for their experience. On this side of the pond, we prefered to keep things simple and trackable at any time.



- Finally, don&rsquo;t micromanage your teammates. Ever.