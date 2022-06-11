This is the first article of a short blog about the Weekly Nerd meetings at the minor Web Development. In this blog I will tell you about my experiences, intresting finds and more about the frontend cases that have been presented to me via the minor.

In this article I will be talking about accessibility for sight impaired. Léonie Watson, who is sight impaired herself and works at in the advisory board at W3C.

# Accessibility for sight impaired with speech

## The early days of text to speech

The history of accessibility as a whole began in 1999 when W3C came out with the Web Content Accessibility Guidelines 1.0. In this guidelines, the W3C made clear what to do if your website wasn't (totally) accessable for everyone. They pushed this idea to every web content developer so the World Wide Web could be used by everyone without problems.

So came also a bigger use of text to speech or screen readers. The first screen reader was already made in 1986 by Jim Tatcher but it could only be used on 1 operating system called DOS. He later made version 2 of his screen reader which also worked on Windows 95.

With these earlier models there were 2 options on the voice that would reader out the words to you, a manly voice and a female voice which was a highly pitched up version of the manly voice.

Nowadays we have multiple types of screen readers based on the following things:
* Gender
* Nationality
* Age

A good example for this is Q. Q is the first gender neutral screen reader. This is not only accessibility but also inclusive of all genders.

Not only is there a bigger variety in voices, also the quality has changed significantly from the second generation to the seventh that we are now in.

## SSML

All these voices register words a particular way. This is done via SSML. SSML or Speech Synthesis Markup Language is an XML-based markup language where developers develop how to convert input text to synthesized speech so that screen readers read it out the right way. Developers can set the pitch, pronunciation, speech rate, volume and much more with this markup language. This language also does things automatically, these things are normal punctuation, such as pausing after a period of using proper intonation when a sentence corrected on a question mark.

SSML helps the screen readers give emphasis on parts of a sentence when needed. This boosts the user experience.

## How to develop for screen readers and sight impaired people

### Structure your HTML the right way
Don't use tags for things the are not made for. You should always use a tag that's specified for a task. For example a header tag should always be used on headers. The screen readers could jump from one to another to let the user scan the article that is on your page. By makinbg a header with a p tag for example, it will be skipped while there could be usefull information for a user.

### Indicate what language the text is in
This one is more for pronunciation of the words. With the language specified, the screen reader knows how to pronounce the words. This will prevent the screen reader in trying, for example, to pronounce Dutch words in English.

Example:
```html
<html lang="en">
```

### Use alt's on image tags
This one looks easy but there's is a twist to this. Firstly, always set a alt text to an img tag. This will be read out by the screen reader in the place of the image so tell in this text what you see in the image. Secondly, Make this specific as possible. Give the user a full experience. Writing "A boat heaving on the water with a dark blue midnight sky" tells so much more than "A boat in water at night".

### Use ARIA Roles
ARIA roles are values that indicate the function of an element or region for screen readers. ARIA roles include main, form, navigation, and search. This could help the user for example so they can easily understand if they are at a form to fill in an appointment with the doctor or they are at the search field, searching for what kind of book they want to lease at the library.

Example:
```html
<div role=”search”>
    <form action="">
        <label for="search">Search:</label>
        <input type="text" id="search" name="search">
        <input type="submit" value="Submit">
    </form>
</div>
```

## Conclusion
I was already made aware by my schooling and the minor that accessibility is something that you know that needs to be done when working on a project, but gets pushed to the back in a corner where it somewhat comes out of again but not really, specially in companies who work with a thight schedule. But the talk of Leonie Watson helped me understand even more that it's something that needs to get a big priority. People who are hold back by the lack of good accessability do not only feel like they are the problem, they also can't do things they need to do for example making an appointment. THis is why we need to stimulate people who run against this problem by seeing accessability as something that isn't just a thig you can push into a corner and never look at it again.

Accessability will always be something that I'm going to push into a company. whether or not it is obvious that it needs to be present. There will always be a person who understands your project another way or can't use your project the way you've intended. That's why it's so important.

## Resources
* Tag Archive - Tink - Léonie Watson. (2009, march 10th). Tink - Léonie Watson - On Technology, Food & Life in the Digital Age. accessed on 10th of june 2022, of [https://tink.uk/tag/screen-readers/](https://tink.uk/tag/screen-readers/)
* Web Content Accessibility Guidelines 1.0. (z.d.). W3. accessed on 10th of june 2022, of [https://www.w3.org/TR/WAI-WEBCONTENT/](https://www.w3.org/TR/WAI-WEBCONTENT/)
* Speech Synthesis Markup Language (SSML) - Speech-service - Azure Cognitive Services. (z.d.). Microsoft Docs. accessed on 10th of june 2022, of [https://docs.microsoft.com/nl-nl/azure/cognitive-services/speech-service/speech-synthesis-markup?tabs=csharp](https://docs.microsoft.com/nl-nl/azure/cognitive-services/speech-service/speech-synthesis-markup?tabs=csharp)
* Juviler, J. (2021, march 4th). How to Design Your Website for Screen Reader Accessibility. Hubspot. accessed on 10th of june 2022, of [https://blog.hubspot.com/website/screen-reader-accessibility](https://blog.hubspot.com/website/screen-reader-accessibility)
