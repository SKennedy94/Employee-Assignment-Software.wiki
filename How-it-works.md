1. <a href="#alg">The Algorithm</a>
1. <a href="#sched">Creating Schedules</a>

<a name="alg" />

## The Algorithm

The application follows a straightforward algorithm. See the following example:

![](https://github.com/AbhishekNose/images/blob/master/ETS/ex1.png)

Bess has been a cashier 5 times, a greeter 3 times, and has helped clean up 2 times. Loreta and Nan have their own respective values. When assigning these employees to their next station, our software will first determine each employee's priority which will go as follows:

![](https://github.com/AbhishekNose/images/blob/master/ETS/ex2.png)

Priority will be determined by the difference between the employee's highest and lowest work counts. For example, Nan's highest work count is as a cashier; a job role she's had 5 times. Her lowest count is in clean up which was 2 times. So we take 5 - 2 = 3 and determine that her priority is 3. The person with the highest priority will get placed first and the person with the lowest priority will get placed last. So based on our calculated priorities above, Loreta will get placed first, Bess will be placed second, and Nan will get placed last. Let's place Loretta:

![](https://github.com/AbhishekNose/images/blob/master/ETS/ex3.png)

Loreta will get placed first since she has the highest priority. We will place her where she has worked the least amount. She will go to clean up and her count at the job will increase to 1. Now let's work on Bess:

![](https://github.com/AbhishekNose/images/blob/master/ETS/ex4.png)

Bess will get placed second because she has the second highest priority. Her lowest count is at clean up, but that spot is already taken by Loreta (only one employee per job role / station) so Bess will have to go to her second lowest job role which is as a greeter. Her count there will increase to 4. Now let's work on Nan:

![](https://github.com/AbhishekNose/images/blob/master/ETS/ex5.png)

Nan has the lowest priority so she is being placed last. Her lowest job role count is 2 and that's in clean up. However, this spot is currently assigned to Loreta. Her lowest job count is 3 and that is for each of the two remaining job roles. Nan cannot be a greeter because that role is being occupied by Bess. So the only job role Nan can be assigned to is a cashier.

<a name="sched" />

## Creating Schedules

In order to use this application, the user must upload an Excel file (.xlsx) that will look like this:

![](https://github.com/AbhishekNose/images/blob/master/ETS/excel-input-example.PNG)

Each row will represent one employee. Each employee consists of an id, first name, and last name. Later on we will implement a 4th field called "date" which will allow us to indicate which dates each employee will work on. This will allow us to generate employee schedules for a particular day. From there, the user can create a rotation. The modal will look like this:

![](https://github.com/AbhishekNose/images/blob/master/ETS/rotation-modal.PNG)

When we hit the "Save changes" button, we will see the following rotation appear on the screen:

![](https://github.com/AbhishekNose/images/blob/master/ETS/rot.PNG)

We will now need to populate the employees column. This will be done by clicking the "Generate Schedule" button. When we click that button, our rotation will be updated to the following:

![](https://github.com/AbhishekNose/images/blob/master/ETS/gen-sched.PNG)

Employees will be placed based on the algorithm we discussed above.