Introduction to operators:

A page is made of combination of widgets. A widget run in the server (That will change with the upcoming browser widgets). 

Basically. a widget return a HTML formatting to be sent to the browser and a result to be processed by the server. The page is a combination of widgets. How to combine them? with the operators:

<|> combine two widgets and return either the first if it validates, or the second, if validates, or failure if none of them validates. It is a general haskell combinator, the alternative combinator.


"validated" means that the user sent a request with values for this widget and their values are OK.

as long as all of them return the same kind of data. In haskell that restriction  is expressed as:

(<|>) :: widget a  -> widget a -> widget a

widget here is really is "View formatting monad", so the type signature is:

(<|>) :: View formatting monad  -> View formatting monad -> View formatting monad

That means that this operator takes two widgets with the same kind of formatting, the same kind of monad (normally the IO monad) , and the same kind of return value and return another widget of the same type that would return a value according with what I have said above.

Really the signature of the operator, in the Control.Applicative module. in the Base library is:

(<|>) :: m a -> m a -> m a

In this case, m specializes into a widget, in the widget monad:  View v m a

that is valid haskell code::
 widget1 <|> widget2 <|> widget3 .....

That is because widget1 and widget2 will be combined and will return a widget that will be combined with widget3 and so on. 

More operators:  

<** has the same signature than <|> but ignores the result of the second widget.  

if the second is ignored why to put it in the first place? Because we need his HTML code, not his result.  All applicative combinators in the case of MFlow, return the formatting of all their widgets.

That is the reason why the standar <*  applicative combinator is not used: this operator ignores both the result and the formatting of the second operand when the first does not validate. <** ever return the formatting of both, no matter if the first validates or not.

**>  as you would imagine does the same than <** but on the right side: it ignores the result of the first operand and return the result of the second.

And that´s all. concerning widgets combinations ....No. Well , there are some others but once this is understood, the rest is to take a look at the documentation of the MFlow.Forms module.

But I said that a widget has HTML formatting. How to add this?. with other combinators.   For example:

"please enter your name " ++> getString  Just ("edit this")

will precede the string to a input box with the second string within.  The result is a widget (because it has the type of a widget) with text formatting added. 

please enter your name <input type="text" name=".."  value="edit this">

In MFlow the intuition is that the arrow ">" incorporates the first element to the second. 

The type of  ++> is:

++> :: formatting ->  View formatting monad result -> View formatting monad result

Note that this time, unlike in the case of **> the first operand is formatting, not a widget.

<++ does the same, but the operands are reversed. The formatting is appended. 

<++ ::  View formatting monad result -> formatting  -> View formatting monad result
 
This weird combination, 

getString Nothing <++  p <<  "text after the text box"

return:

<input type="text" name=".." >  <p> text after the text box </p>

"p" produces a HTML paragraph  tag (it is from the blaze-html library), and the operator << add content inside the tag.   Because the latter is "stronger" than  <++, the paragraph is created and assembled before the <++ incorporates that formatting to the widget.

How strong is a operator in relation to others? This is managed by the operator precedence. More on that later.

what if we want to enclose the formatting of the whole widget inside a HTML tag?

This expression:

div <<<  getString Nothing <++  p <<  "text after the text box"

will enclose all within a "div" tag. Why it does not enclose only the text box? because <++ is stronger than <<<.  The latter is the weaker combinator. 

The type signature of <<< is:

(<<<) ::  (formatting -> formatting) -> View formatting monad result -> View formatting monad result.

This signature is similar to the one of <<: the first operand is a formatting tag that expect more formatting to enclose it,  in the case of <<  the formatting is as such. in the case of <<< the formatting is the one of the widget, and return a new widget.


take care with the operator <<< since it is too weak. For example:

b <<  "please enter the name" 
++> p <<< getString Nothing <++ p << "text after"

because ++> is stronger than <<<, it will get p for him, but because p is  not  of type  widget, but (formatting -> formatting), Haskell will produce an horrendous message telling so.

To allow p to enclose right side and create a widget, to make ++> happy, just enclose it in parenthesis:

b <<  "please enter the name" 
++> (p <<< getString Nothing <++ p << "text after")

the weakness of <<< is the source of most of the type errors when creating pages in MFlow.
