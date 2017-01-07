<h2>Motogymkhana Android App</h2>
This app shows results and rider info for Motogymkhana competitions. Currently, it is in use in the Netherlands and in the European Championship. 

A User Manual is available, click on the "User Manual" side bar link.

The app shows you results of Motogymkhana races. Results are live updated during a race. Results are also available at [[gymcomp.com|https://www.gymcomp.com]].

The app uses<ul>
<li>[[Ormlite|http://ormlite.com/]]
<li>[[Butterknife|http://jakewharton.github.io/butterknife/]]
<li>[[Robolectric|http://robolectric.org/]]
<li>[[Toothpick|https://github.com/stephanenicolas/toothpick]]
</ul>

<h3>Ormlite</h3>
Ormlite is an ORM library for Android. Using ORM makes maintenance of your app database code easier and more straitghtforward. 

<h3>Butterknife</h3>
Butterknife lets you inject Views in your Activities and Fragments so your code looks less cluttered.

<h3>Robolectric</h3>
Robolectric is a unit testing framework that allows you to test classes independent of Fragments and/or Activities while they still have a context. Robolectric creates a mock context that uses the resources and everything of your app. I use separate modules for dependency injection in unit tests, which allows me to mock API calls and test Http code without having to access the API in my unit tests.

<h3>Toothpick</h3>
From 2009, I used have RoboGuice for dependency injection. RoboGuice is a library that wraps [[Google Guice|https://github.com/google/guice]] and makes it suitable for Android. Roboguice is now deprecated. The last working version (it still works) is 4.0, you can find that at the Roboguice github page as branch rg-4-final.

Roboguice was replaced by Toothpick by Stephane Nicolas, based on his knowledge of and experience with Roboguice (afaik). 

[[Here|https://speakerdeck.com/stephanenicolas/toothpick-a-fresh-approach-to-dependency-injection-di-on-android]] is a comprehensive presentation about Toothpick and how to use it.

<h3>Server project</h3>
This is the github page for the API server: https://github.com/xtien/motogymkhana-server
and for the web GUI: https://github.com/xtien/motogymkhana-server-ui
