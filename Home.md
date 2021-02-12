Welcome to the tssml wiki!

TSSML stands for Template Substitution Script Marker Language.  It is a jactation to call it "language", but anyway I patch this name will a "script", hoping to make it more opportune. 

You must have used "substitution" in many occasions. For example, in SQL, you use  
<pre> select * from emp where name=&1  
</pre> 
Here "&1" is a substitution variable.

And when you run that in SQL*Plus, you got this:
<pre>
SQL> select * from emp where ename = &1;
Enter value for 1:
</pre>
You provide your commands to SQL*Plus, who then acts as a interpreter. It detects substitution variable and ask you for input. When you provide a value, e.g. 'John', above SQL is changed to 
<pre>select * from emp where ename='John'
</pre>
and SQL*Plus can execute it. If you used this before, you must known that you cannot provide John instead of 'John', because here is a pure text substitution -- whatever you provide replaces the placeholder "&1". We know that below SQL will fail, because John will be regarded as a keyword or a column name:
<pre>
select * from emp where ename=John
</pre>
But why we need a “language", isn't "&1" a simple and good solution?
Let's change to another example. If you are a client manager, you need to write statement to a client like below:
<pre>
Hi John,

As a valued customer of our business, we would like to provide you below new year packages ：
1）One year free car wash 
2) 15% discount on all your purchase between 2021/02/01 and 2021/05/01.

You can also log in to our website to explore the most recent sale events with your promotion code "john20210201_2021051".

Sincerely,
XXXXX
</pre>
You have 100+ such clients, and each might have different "bonus". And this is just one of your thousands things you want to do this year. You don't want to write program for each of such idea. And you do not want to bother your "Dev-Op" team to much on this.

TSSML here can help you turn this letter into a template. You can use this template, easily adjust it and abandon it without regret.

Assume you are using Linux/Unix. 
Firstly you can a empty file and name it as below:
<pre>
{{{fi_gen2 id in &lt;&lt;&lt;MY_CLIENT_DICT>>> name in {{{hash_keys &lt;&lt;&lt;MY_CLIENT_DICT>>> ###id### client_name}}} fi_name: ###name###_###id###_letter.txt fi_args: ###id###  ###name###}}}
</pre>
Yes, this is a file name, not a statement in a file. And indeed MS Windows won't allow this name, but Linux does. We can discuss options on Windows later. For sure, it can be easily resolved. 

Basically, when "interpreter" sees this "file name", it will look into the MY_CLIENT_DICT to iterate each client id and the name associated with it. And it will create a letter(mail) file, the letter file will be named as "client_name"_"client_id"_letter.txt, e.g. John_0001_letter.txt, Tommy_0002_letter.txt, John_0003_letter.txt , etc. 

But what the deuce is the <<<MY_CLIENT_DICT>>>? 

We hope it is a hashtable properly structured as we wish. However, as the SQL example earlier, for which we hoped use would provide 'John' not John. It looks out of the scope of TSSML and becomes a responsibility of the user. Unlike 'John' that is so obvious to user, <<<MY_CLIENT_DICT>>> and its "proper" structure is too mystery for user to guess. We will discuss this later in this wiki. For now, we assume the interpreter understands it well, and we can focus on the syntax as first step.

Simply speaking,  &1 = <<<variable_name>>>> in TSSML. We enclose a substitution variable in TSSML with a pair of <<< , >>>. 
And one new thing here is {{{function_name arg1 arg2 arg3....}}}. We enclose a function call in TSSML with a pair of {{{ , }}}. 
And you can easily tell,  fi_gen2 and hash_keys are the two functions I used in the file name.

###id### ，is to get value of a so-called stacked variable, which is not provided by user. It is quite the same as variable in any script language. So a series of client_id and client_name are found in <<<MY_CLIENT_DICT>>> and is assigned to stacked variables (id,name) respectively and iteratively. For each iteration, that tuple will be used to generate a file accordingly. 

Please note, there is no comma in the argument list, comma must be carefully used because it is also very very common in any document. For such common character it is the better not reserve it as special character or keyword in TSSML. So TSSML uses <<<>>> not <> to enclose variable. 

Another question might be, why not use bare word? Again bare word is every word in the file, so you cannot use it.  

No more trifles. A single "template" file for multiple clients is now created, but what is the content of the file?

Now, we open this file , whose name is 
<pre>
"{{{fi_gen2 id in &lt;&lt;&lt;MY_CLIENT_DICT>>> name in {{{hash_keys &lt;&lt;&lt;MY_CLIENT_DICT>>> ###id### client_name}}} 
fi_name: ###name###_###id###_letter.txt fi_args: ###id###  ###name###}}}".
</pre>
We now add content to this "template file" as below:
<pre>
{{{get_args client_id_passed  client_name_passed}}}
Hi ###client_name_passed###,

As a valued customer of our business, we would like to provide you below new year packages ：

{{{define i}}}
{{{set i=1}}}
{{{foreach m in {{{{hash_keys &lt;&lt;&lt;AVAILABLE_PROMOTIONS>>> ###client_id_passed###}}}
###i###）###m### 
{{{set i=###i###+1}}}
foreach}}}

You can also log in to our website to explore the most recent sale events with your 
promotion code "{{{lc ###client_name_passed###}}}_&lt;&lt;&lt;VALID_DATE_RANGE>>>".

Sincerely,
&lt;&lt;&lt;MY_NAME>>>
</pre>

