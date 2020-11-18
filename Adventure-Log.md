# Logbook on what I've tried, what worked and what didn't.

## Kickoff
Today, I followed a kick-off lecture by two representatives of The Volkskrant. The general scope of the assignment was discussed.

## First Stand-up
Together with my 'support group' — six colleagues of this course put in a team to assist each other on issues — I now have a daily stand up at around 16:00 to discuss our progress and stuff we've learned for the day and any problems we faced.

## Baby steps
We all made our first steps towards working with functional programming patterns. This is not much of a challenge for me yet, as I have quite a lot of experience with JavaScript array methods, for example. I did learn a bit about functional programming in the sense that it should only take a value and yield a new value, not modify the initial value.

## 1-on-1 check-ups
Today I had a call with Robert, one of the lecturers of this course. We discussed my progress so far and how I'm planning to challenge myself. He said he was impressed with my skills so far. That was a nice compliment. Though I think I still have a lot to learn regarding D3 at this point.

## Cleaning up data
Using the data from the Information Design survey conducted a few weeks prior, I started looking into ways to use the aforementioned functional programming principles to clean up this dataset. From simple stuff like removing blank entries, to more advanced stuff like slicing, grouping and reordering bits of text.

## API Practice
Besides cleaning up existing data, I spent today looking for ways to utilize the data from the RDW for in the final assignment. I connected to their API using `fetch` and did some data manipulation on the returned values. See [`cars.js`](https://github.com/didiercatz/functional-programming/blob/main/clean-up/cars.js/)

## 'Face-to-face' with D3
Following [Curran Kelleher](https://www.youtube.com/watch?v=_8V5o2UHG0E)'s course, I learned how to use D3 appending and transitions to create an animated — slightly creepy looking — SVG face. It can be seen [here](https://catz-fp.netlify.app/face/).

## First Charts
Continuing the aforementioned tutorial, I started to create my first chart using my cleaned-up data. This was a bit harder than I intially expected, but it just took some getting used to the way stuff works in D3.