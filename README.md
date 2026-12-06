# Pomodoro Art

A Pomodoro timer that shows you a painting from the Metropolitan Museum of Art.

The painting starts out very blurry. As the time counts down, it gets a little clearer every second. When the timer reaches 00:00, the painting is completely sharp and you find out what it is.

(A Pomodoro timer is a simple focus timer: you work until it rings, then take a break.)

## How it works

- **Start** begins the countdown.
- **Pause** stops the countdown. The painting stays at the same blur. **Resume** carries on from there.
- **Reset** puts the timer back to the start and blurs the painting again. You keep the same painting.
- **At 00:00** the timer stops, a bell rings once, and the painting becomes fully sharp. The page then shows the painting's name, the artist, the year, and a link to read about it on the Met's website (it opens in a new tab).
- **Restart session** starts over with a brand new painting.

The name, artist and year stay hidden until the timer finishes, so it's a little surprise each time.

> **Note about the timer length:** the timer is currently set to **10 seconds** so it is quick to test. It is meant to be 25 minutes. To change it back, edit the line marked `TEST SETTING` in `index.html`.

## Where the paintings come from

Every painting, and every detail you see, comes from the Met's free [Collection API](https://metmuseum.github.io/). The app only uses paintings that the Met says are in the public domain and that have an image.

The Met's API doesn't need a key or an account, and this app doesn't use one.

## What happens when something goes wrong

- If the Met doesn't answer, or sends back something the page can't use, you'll see a friendly message where the painting would be: *"We couldn't load a painting right now. You can still use the timer. Refresh the page to try again."*
- The timer and all the buttons still work, even with no painting. Pressing **Restart session** tries to load a painting again.
- If a painting can't be used (for example, its picture is missing), the app quietly tries another one, up to 5 times, before showing the message.

## Live link

[add live link here]

## Credits

- The paintings and their details come from the [Metropolitan Museum of Art](https://www.metmuseum.org/) and its Open Access collection.
- Built by [your name].
