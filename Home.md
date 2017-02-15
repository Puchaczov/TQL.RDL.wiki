#Language Reference Book
This small book presents language to express complex time patterns. If you require to do some repetitive tasks with some specific time dependencies, it's good to look here and find if it can be usable for you. This language had been created by author becouse more serious scheduling tasks can't be handled by CRON based tools directly. Instead there are many 'workarounds' like splitting expressions or coupling time pattern processing with task. Constantly repetitive questions about creating such unprocessable by standard tools expressions make author to build the tool that will resolve this problem. It doesn't mean that CRON - based tools are useless from now, this language can be potentially perfect complementary. Even more, as author intuits - you could translate every cron expression to equivalent expression but it won't work the opposite dirrection. So as author, I would like to invite you to look around what this language can bring to you, what kind of problems it can solve. Maybe even you will use it some day!

##What kind of problem can be solved 
Every programmer who deals with business requirements had to deal sometimes with tasks that has to be executed with some time requirements, for example at specific day and hour. For very few cases existing tools provides direct way to handle such cases, but there are some that you're not able to solve. For example when you would like to schedule tasks from some specific date until other date.

##This language looks a bit like SQL!
As it was intended to looks like! I designed it becouse I recognize that the descriptivity of this SQL can be very helpful in terms of readability of expression. And also, it was fun to make it that way :-) 

##Syntax
Syntax of this language is very simple and consists of few basic parts. Let's see it below:</br>
`repeat every [numeric partOfDate]s | [partOfDate] where [condition | [operator condition]] start at [start_date] stop at [stop_date]`. All part of language will be described to let you know how to construct your own queries.

###Repeat at
Allows to chose resolution of time pattern. Becouse you don't always want to move on the timeline by adding the smallest fraction of time, you can chose from supported fractions as **seconds, minutes, hours, days, months, years**. Each of the resolution can be also modified by adding numeric before fraction so 5 seconds mean 0, 5, 10 and so on...
###Where
Where clause is the most complex part of the query that allows you express your time pattern. It checks if reference time fits the conditions. Don't be sad, you don't know what is reference time, it will be described a little bit later.

> **You should know:**
> Basic operators that logically separate your conditions are `and`, `or`.  
> Arithmetical operators are valid and usable in query. There are `+`,`-`,`*`,`/`,`%` arithmetic operators.
> Logical operators are valid and usable in query. There are `>`,`>=`,`<`,`<=`,`=`,`not`,`is`,`is not`.
> There are some complex operators like `case` or `between` operator that will help you form your complex expression.

####Arithmetical operators
You can mix operators to form a complex expressions. It's prety allowed to something like `8 + (2 * 5) - 4 + 1`. Operators precendence will be properly recognized and expression will be calculated correctly.

>Tip: try to avoid excessive expression calculation. If there is value that can be calculated before evaluation starts, it's much better to execute it in native code. Less instructions for VM are always better than more.

####Logical operators  
There are common operators that can be used by you to make comparsion between values, It shouldn't be mysterious that there are possibilities to create complex expressions like `8 + 4 > (2 + 2) - 10`

####Complex operators
Complex operators can be very usefull to improve readability of the provided expression. Let's see first operator

    case 
        when [expression]
        then [expression | numeric | datetime | string]
        ...
        else [expression | numeric | datetime | string]
    esac

Must starts with keyword `case` and ends with keyword `esac`. It allows to conditionally performs expression or return specific value when one of the conditions is true. It is allowable to return another expression in score of executing this expression.

> Returning expression can sometimes improve readablitiy of script.

Another operator to use is:

     expression between expression_min and expression_max

which determine if some `expression` is greater or equal of `expression_min` and less than `expression_max`

> Although there is already so much operators supported there is still lack of supports for unary minus operator.

####Functions support
It wouldn't be so usefull to define such patterns without possibility to get some frations from date and use it in some way. That's why it is possible to use some default functions that extracts some values from reference time. In a way you can call it, you will fast catch it that mixing them with operators is pretty valid and desirable to achieve required effect. This methods should cover most of user requirements but if he's hungry enough, there is possibility to register it's own function. Let's enumerate them all then!

* `IsLastDayOfMonth`
* `IsDayOfWeek`
* `IsEven`
* `IsOdd`
* `Now`
* `UtcNow`
* `GetDay`
* `GetMonth`
* `GetYear`
* `GetSecond`
* `GetMinute`
* `GetHour`
* `GetWeekOfMonth`
* `GetDayOfYear`
* `GetDayOfWeek`
* `IsWorkingDay`

##Working with library
Becouse this language is not standalone executable, you will need to look how to execute the query or construct the request to get the evaluator. As I point you, this library operates on principle requests. It works that way becouse I recognized that It's not obvious what kind evaluation user would want to receive. One person would like to evaluate script it to date's (so execute it), other would want to transpile it to another languate. I just wouldn't want to limit users to build their own evaluators.

###Instantiating evaluator
 