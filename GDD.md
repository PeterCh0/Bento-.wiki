Welcome to the Bento- wiki!

# Objective
>The objective of Bento! is to serve customers as quickly and accurately as possible before the day ends in order to earn the most money. Money will represent the player's score, so the player essentially is playing to beat their or their friends' high scores.

# Gameplay Mechanics
>Bento! is a single player, fast-paced, restaurant themed arcade game. The player helps customers one at a time by matching the customer's order by tapping the buttons corresponding to the order the correct number of times. However, the customer has a patience meter, which if allowed to run out before the food is served, causes the customer to leave your shop, disappointed. There are different types of customers that have different patience levels, payout distributions, food preferences, and animations. From time to time, the player may encounter a "boss" customer, the food critic. Food critics, if not served correctly, write harsh reviews of your restaurant on the web and cause the next ten or so customers pay you less money and the tip mechanic will be disabled. If served correctly, the critic raises your shop's reputation and the next several customers pay more for your meals. As the day goes on, the patience levels of the customers are slightly reduced.

# Level Design
>Bento! will only contain one level in which players serve as many customers as they can before the day is over. The difficulty will increase as time goes on from decreased customer patience stats. Also, food critics will either spawn for every ten or so customers or will have about a ten percent rate of spawning (haven’t decided yet)

# Technical

## Controls
>The controls consist of the UI buttons, four gameplay buttons to tap, tapping the customer to serve the food, and a circle gesture.

## Scenes
>There is a title screen with buttons to the Gameplay and Tutorial scenes. Also, after the player finishes in the Gameplay scene, there will be a high score scene that loops back to the Gameplay scene.

## Classes/CCBs
>+ MainScene
+ Gameplay
+ HighScore
+ Tutorial
+ Customer
+ Customer2
+ Customer3
+ Customer4
+ FoodCritic
+ Money

#MVP Milestones
### So Far:
>Implemented the four buttons, one type of customer, a payout system depending on order accuracy, a combo system for consecutively matched perfect orders, the customer patience level timer, and some placeholder art.

### Week 1:
>+ Implement another type of customer
+ Implement random customer spawning.
+ Add a day timer
+ Begin layout for game art

### Week 2:
>+ Implement other types of customers with random spawning
+ Implement circle tea gesture
+ Start working on tutorial
+ finish concept for table, background, and buttons.

### Week 3:
>+ Implement food critics with spawn timings
+ art for other types of customers and critic
+ animate the different emotions and other background movement.

### Week 4:
>+ Finish the tutorial scene
+ Implement the high score scene
+ Finish and clean up animations
+ Start on title screen art

### Week 5:
>+ Finish title screen art
+ Finish polishing the animations
+ Finish any other animations
+ Ship my app (if done)

### Week 6 (Final Week):
>+ Wrap anything up
+ Ship my app