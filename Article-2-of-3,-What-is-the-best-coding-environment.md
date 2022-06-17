This is the second article of a short blog about the Weekly Nerd meetings at the minor Web Development. In this blog I will tell you about my experiences, intresting finds and more about the frontend cases that have been presented to me via the minor.

In this article I will be talking about how to make a coding environment that is best suited for you and your situation. This atricle took inspiration from the talk of Chanel of the company Triple. In her talk she talked about what their frontend setup looked like at Triple. In this article I will talk about a wide look of what you preferably need in a coding environment and what my coding environment looks like now.

# What is the best coding environment?

You want to make a website but for that to happen, you need tools to make the process easier. Then the question comes to mind, "Which tools do I need?". This isn't an easy answer to get because everyone has his/her own preferences when it comes to tools. But there is broadly speaking things you need to code and some tools that can make your coding life much easier and faster. In other words a good coding environment helps the productivity of a developer.

The size of things you need for a good environment starts actually at the situation of the developer. Is it a hobby project or is it a project for a customer? Does the project need to be maintained by the developer in the future? 

## What do you need to code?
Aside from a computer (preferably one with reasonable specifications), the first thing, and also the biggest thing in my opinion, that you need to code is a coding editor. Without this, coding becomes to complex and too hard to comprehend, given the complexity of software development today. 

**But why would you use a coding editor?**

In my eyes, the advantages of coding editors compared to a notepad are way bigger. A coding editor not only gives you a better overlook of multiple files at once, coding editors also have features that can do the following:

* The editor can check for errors to prevent you from getting errors in the browser
* It can auto-complete your code for you or give you suggestions so it becomes faster to code
* Facilitate navigation to other code files and resources so you don't have to search the whole path by yourself

There are probably way more little or big advantages that can be achieved by extensions that can be installed in the editor itself.

### Which editor is the best?
There is not 1 editor that is the best in everyone's situation and preference, but there are some features to look out for.

* **Main features:** Syntax highlighting, auto indentation, auto-completion, brace matching, showing line numbers are present or at least some of them.
* **User experience:** Is it easy to write and learn code without to many problems?
* **Speed:** The editor is fast and doesn't take too long to load or process an action.
* **Availability:** Is the editor available on your operating system?
* **Git support:** As git is the standard version control system, you will want to ensure your code editor has Git support.
* **Keyboard shortcuts:** Are keyboard shortcuts supported?
* **Multiprogramming language support:** Are multiple languages supported for in the future when making a new project in another language?
* **Multiview:** Can you open multiple files at once next to each other?

With this features, coding becomes way easier and faster.

### Knowledge

When writing code, it obviously is good to know how to write the language that you are using. But knowing everything of the specific language is something not every developer can. What every developer needs to know though is where to look if you run into problems. This is why developers often say "Google is your best friend". Websites like stackoverflow are key for problem solving as you are probably not the first person who ran into a specific problem.

### Extentions

I've already talked briefly about extentions and how it can help you immensely. Extentions are pieces of software you can add to your coding editor to make your experience easier. There are thousands of extensions so which ones you need becomes a tale of preference and situation again. I would like to add that you don't really need to have extensions but they help you where needed so they are recommended.

Some extensions I think are a must have, are linters and formatters. Linters are a tool that analyzes source code to flag programming errors, bugs, stylistic errors, and suspicious constructs. For example, if you don't write a closing ; in javaScript, the linter will notify you so you don't have to search hours for a tiny bug like this.

Formatters are more for making your code readable. When someone else needs to be able to read your code, they need to see where a part of the code starts and where it ends. This helps preventing errors, make the change another person needs to do way faster as they don't have to search through your code. You could compare not using formatters to not using headings and paragraphs while writing a book. I would also like to add that code comments work the same way. try to oblige yourself to wrtie comments on what the code does and what it's used for. This way you could prevent another person to not break your code even more when a problem occurs.

## My environment

*Notice:* I'm not implying my environment is the best environment. The purpose of this part of the article is to make a suggestion what you could do for an environment

As coding editor I use Visual Studio Code. Visual Studio Code is easy in use and ordered from the start. I also used other editors and notepads before as the likes of Notepad++ and Sublime but they are somewhat limited with extensions and not easy to add them either. With Visual Studio I use the likes of the following extensions:

* Auto rename tag, for when i need another tag in the same place. This will change the opening or closing tag depending on which one you changed and rename them to the tag you called the other tag.
* Language supports, for example ejs. This will give a suggestion which tag I could use in a given situation.
* ESLint, a linter I find not too pushy but gives you a good heads op where needed. Some linters are too strict with warnings and as you're fixing bugs and see other warnings, I tend to change my priority when not actually needed at that time.
* Prettier, a formatter I find easier to use than Beautify which I used before. Prettier formats your files on save where beautify does it on a specific input in the editor.
* Github, an intergration to save my projects to Github faster.

With that I only have 1 environment. Companies like Triple for example tend to have a developer environment where new changes can be tested without consequences. As I'm not working for a company which has customers and live websites that need to be live and not crash, I don't need 2 environments for different uses.

## Conclusion

I've found this research very refreshing on why it's handy to have a good look at the way you have your environment set up. As I'v said multiple times now, it all comes down to preference and the situation you're in but if you think there's a river that needs a bridge to get to the other side faster, you need to build that bridge or in this case find the missing extension(s) or another coding editor that suits you better.

This field of work is growing rapidly so new ways of helping you write code are always up and coming, one better than the other. That's why to keep your eyes peeled and ears open to suggestions of other developers.

The talk from Chanel of Triple was a good way to look at a fairly big company and see similarities in the environments, even though they have multiple ones.

"Hobby" environments like mine are obviously smaller but the same things help a developer on a bigger scale like a production environments.

## Resources

* Talab, Z. (2021, 24th of august). How to Choose A Code Editor. Developer.Com. Accessed on 11th of june 2022, of [https://www.developer.com/languages/how-to-choose-a-code-editor/#:%7E:text=Code%20editors%20allow%20coders%20to,syntax%20highlighting%20and%20code%20lookup.](https://www.developer.com/languages/how-to-choose-a-code-editor/#:%7E:text=Code%20editors%20allow%20coders%20to,syntax%20highlighting%20and%20code%20lookup.)
* Guimarães, G. (2020, 3th july). What is a linter and why your team should use it? SourceLevel. Accessed on 11th of june 2022, of [https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it](https://sourcelevel.io/blog/what-is-a-linter-and-why-your-team-should-use-it)
* Schäferhoff, N. (2019, 10th of juli). Code Formatting and Code Comments – A Beginner’s Guide to Do It Right. Torque. Accessed on 11th of june 2022, of [https://torquemag.io/2019/07/code-formatting-guide/](https://torquemag.io/2019/07/code-formatting-guide/)