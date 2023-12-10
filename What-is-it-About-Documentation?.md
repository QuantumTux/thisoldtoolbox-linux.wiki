# What is it About Documentation?
I mean, could someone please explain, why do so many people freak out when asked to **_document_** their code?

`OK, yes, this is more of a personal rant than anything else. So sue me.`

## It's Not Hard
If you look at my code, pretty much everything has a somewhat-standard documentation header. It says a few words about what the tool does, gives requirements, usually has some notes about limits or corner-cases or weirdness I found, mentions any glaring deficiencies I might know about but haven't yet addressed, lists things I need to do in the code, and contains a change log.

Really, it's not that hard to do.

Trust me, you don't have to write [War and Peace](https://en.wikipedia.org/wiki/War_and_Peace).

## Comments Are Code For Humans
Give 100 programmers a coding problem, and you'll get 128 different programs. There's always a perfectly valid solution that is different from whatever you wrote. Look at this (admittedly simple) example in modern BASH:

    export MY_STRING='This is a test'
    echo ${MY_STRING} | awk '{ print substr($0,1,length-2) }' )
    echo ${MY_STRING:0:(-2)}

The output **from both _echo_ statements** is `This is a te`

Two different methods, exact same output. My point is not that one method is "wrong", or that the other method is "better". My point is that **not everyone thinks the same way**. Code that is blindingly obvious to me may be confusingly obscure to someone else, and vice-versa. 

Well-written comments don't explain **what** your code does - they explain **why it works the way it does**. They reveal your design in human terms.

`The code is for the computer, the comments are for whoever has to maintain your code.`

Plain language is fine; no one expects comments in [iambic pentameter](https://en.wikipedia.org/wiki/Iambic_pentameter).

# What Is The Problem Communicating?
Most of my tools have a `Help` screen; it gets displayed when the tool is invoked with a **-h** parameter. I usually take the time to format similar to a **man** page, and try to make it readable using some basic formatting, screen colors and highlighting - again, it's for my fellow humans and, really, it's not that hard (I use a standard template).

Not that long ago, I worked with a guy who thought himself so clever for coming up with:
> I'll put the text of my 'Help' screen in a block of comments, and I'll make each line start with '# HELP' so I can **grep** my script and get those lines and use **awk** to chop off the leading text.

He was more about the letter than the spirit of the idea. Sure, it works (kinda). No real way to enhance the readability or control formatting; just a plain text dump and hopefully there'd never be a mistaken RegEx match.

The problem? He forgot it wasn't about him. His primary concern was not "How can I effectively communicate with the people using the code I've written?" Instead, his first thought was "How can I slap something together that is quick and easy for me to do?".

Instead of considering it the mark of a professional, he thought of documentation as a burden, an annoying chore, and an opportunity to use his talents to avoid effort rather than to communicate.

At least he recognized the need for documentation, I suppose.