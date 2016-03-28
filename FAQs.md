1. [How to push to next view by clicking on table cell with using storyboard?]    (http://stackoverflow.com/questions/11327052/push-to-next-view-by-clicking-on-table-cell-with-using-storyboard)

2. [How to remove arrow in tableview?](http://stackoverflow.com/questions/2559379/how-to-remove-arrow-in-tableview)  
![](http://i.stack.imgur.com/x6Dv2.png)  

3. [How to change the color of a TabBar in Swift? Image as Background in Navigation bar?] (http://stackoverflow.com/questions/30553292/how-to-change-the-color-of-a-tabbar-in-swift-image-as-background-in-navigation)  

4. [What's the difference between synchronous and asynchronous calls in Objective-C, versus multi-threading?](http://stackoverflow.com/questions/21122842/whats-the-difference-between-synchronous-and-asynchronous-calls-in-objective-c)  

5. [How do I pass data between two scenes in Swift?](http://stackoverflow.com/questions/32290460/how-do-i-pass-data-between-two-scenes-in-swift)    
OK! So instead of using a segue. WHICH YOU CANNOT DO WITH AN SKSCENE. I used a struct. I put the struct outside of one of my scenes that I wanted data to be passed from, and made sure the data was being fed into the struct. I then accessed the struct from another scene and it works perfectly! `struct Variables { static var aVariable = 0 }` this is the struct I have it set to 0 but it will be updated automatically when the score is recorded at the end of the run of my game. I then accessed it like so in another scene: `print(Variables.aVariable)` This prints the variable from the struct in my new scene. I can also turn this struct into a string and use it for a label node.  

6. [TabBarController.](https://www.youtube.com/watch?v=d1_X0DQdY8o)  

7. [Loading Images Asynchronously and storing with NSCache and NSURLCache.](https://www.youtube.com/watch?v=BIgqHLTZ_a4)  

8. [How to group table view cells in swift?](https://www.youtube.com/watch?v=-yeaLC0jgss)
