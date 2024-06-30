Welcome to the PyPwi wiki!

# How To Use

I will teach you how to use PyPwi. First let's start the first made, pysf aka python storage file. first to start using pysf type:

> from PyPwi.pysf import * (Well there are other ways to do this and you can research those but this is how I like to do it)

This will import the file pysf. Now you might be wondering why do we type 'PyPwi.pysf'? Well, that's because the 'PyPwi' is the name
of the folder while the 'pysf' is the file/import we are wanting to use and the '*' means _all_.
Now in order to save data we are going to need to make a file with pysf to save our data in. So to do that we need to type:

> file = Make_File(your file name)

Now let me explain the code to you. 'file' is a variable, and the variable is containing a file you just made. 'Make_File(your file here)' so this
as you can tell is Making a file and in the '()' should be quotes or a variable that is a string and in the string put what you want to name your
file. So, now let's move on to being able to right to a file. So here's some code:

> file.write_to_file(what you want to right in quotes, file name)

Now let me explain this code to you. 'file' of course is the variable and (make sure to add that '.' ok) and the 'write_to_file' is a function from pysf and this allows you to be able to put text in the file and make sure to put it in quotes. And finally after you put what you want to
say put a comma and the put the file name of the file you made.

Well, if you didn't know you can't read/print the file without closing it but don't worry well get to being able to reopen it. So, here's some
code:

> file.close(file name (in quotes))

So, you probably know what the 'file' does and if you don't... I'll go over that, So, that is just the variable of the 'Make_File()', now moving
on, (make sure to add the '.') the 'close()' is just telling python to close the file but like I said I'll go over how to reopen it.
and in the '()' you add your file name in quotes.

Now after that you probably want to print this file already so let's get to that. So here's some code:

> file.print_file(your file name (in quotes))

So, you should remember what the 'file' does and also to add a dot/period after so let's get to the other stuff, the 'print_file()' you might be
able to tell what that does but that really just is a function telling python to print what's inside of it and now make sure your file name is
in the '()' and also in quotes.



Ok, so now that you passed Making a file Let's work on opening a file. So here's some code:

> file = Open_File(file name (in quotes))

So, you probably remember what 'file' is. But what the 'Open_File()' is a function telling python to open a file and in the '()' put the file name of what file you want to open in quotes. So this will be quicker because everything else is the same like writing to a file and printing it and
that stuff but there is one thing different that only works for 'Open_File()' and that's the 'clear()'. Here's the code:

> file.clear(file name (in quotes))


So, the 'clear()' is a function telling python to clear the file. In the '()' put the file name in quotes and it will clear the data. Oh, and
put this before the 'close()'.