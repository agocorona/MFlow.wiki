Introduction to operators:

A page is made of a combination of widgets. A widget run in the server (That will change with the upcoming browser widgets). 

Basically. a widget return a HTML rendering to be sent to the browser and also a result to be processed by the server. The page is a combination of widgets. How to combine them? with the operators:

`<|>` combine two widgets and return either the first if it validates, or the second, if validates, or failure if none of them validates. It is a general haskell combinator: the alternative combinator.


"validated" means that the user sent a request with values for this widget and their values are OK.

Both widgets must return the same kind of data. In haskell that restriction  is expressed as:

      (<|>) :: widget a  -> widget a -> widget a

`widget` here is defined as `View rendering monad`. So the type signature is:

      (<|>) :: View rendering monad a -> View rendering monad a-> View rendering monad a

That means that this operator takes two widgets with the same kind of rendering , the same kind of monad (normally the IO monad) , and the same kind of return value and return another widget of the same type that would return a value according with what I have said above.

Really the signature of the operator, in the Control.Applicative module. in the Base library is:

      (<|>) :: m a -> m a -> m a

In this case, m specializes into a widget, in the widget monad:  `View v m a`

For example:
     
       wlink True "accept"  <|>  wlink False "deny"

Is a widget that return either `True` of `False`, and produces two links with "accept " and "deny" texts together. To separate them, we need additional rendering .

that is valid haskell code::
       widget1 <|> widget2 <|> widget3 .....


That is because `widget1` and `widget2` will be combined and will return a combined widget that will be combined with widget3 and so on. 

More operators:  

`<**` has the same signature than `<|>` but ignores the result of the second widget.  

If the second is ignored why to put it in the first place? Because we need his HTML code, not his result.  All applicative combinators in the case of MFlow, return the rendering of all their widgets.


That is the reason why the standar `<*`  applicative combinator is not used: this operator, due to the definition of the Widget data type, ignores both the result and the rendering of the second operand when the first does not validate. `<**` ever return the rendering of both, no matter if the first validates or not.

For example, this is a combination of a text box and a button. The result is the one of the text box:

       getString Nothing <** submitButton "submit"

`**>`  as you would imagine does the same than <** but on the right side: it ignores the result of the first operand and return the result of the second.

Then there are additional standard applicative combinators `<$>` and  `<*>`. Lets give an example. Imagine that you have this data:

       data Person = Person {name :: String, age :: Int, address :: String}

This is a widget that return `Person` data , when the three text boxes entered by the user:

       Person <$> getString Nothing
              <*> getInt Nothing
              <*> getString Nothing

the type of this widget is:

       View rendering monad Person

Why? How?. What is the signature of these operators? That is beyond the scope of this text. You can enter [Hayoo](http://holumbus.fh-wedel.de/hayoo/hayoo.html) and look for the documentation of the Applicative operators.

And that´s all. concerning applicative combinations ....No. Well , there are some others but once this is understood, the rest is to take a look at the documentation of the MFlow.Forms module.

Then there are monadic combinators. Briefly a monad make use of the do block, that express a sequence of monadic statements. What the program does depends on how the monad is defined. In the case of the Widget monad, it is defined in a way that the sequence stops at the first widget that is not validated and return invalid.

       do
         r <- widget1
         s <- widget2 r
         ...

This sequence only send to the server the rendering of the first widget. when it validates, then it send also the second and so on. That makes possible some nice interactions that look like console applications, but more flexible. 

You must know, `page` loop until some widget produces a valid result. Adding a widget that does not validate at the end of a monadic sequence guarantees that the page will be presented again and again, unless another alternative widget is pressed.

The `wcallback` operation does the same sequencing, but it erases the rendering of the previous widgets in the sequence.

But I said that a widget has HTML rendering . How to add this?. with other combinators.   For example:

       "please enter your name " ++> getString  Just ("edit this")

will precede the string to a input box with the second string within.  The result is a widget (because it has the type of a widget) with text rendering added. You must have the `OverloadedStrings` extension to be able to accept string as valid HTML by the blaze library. The HTML produced is:

       please enter your name <input type="text" name=".."  value="edit this">

In MFlow the intuition is that the arrow ">" incorporates the first element to the second. 

The type of  ++> is:

       ++> :: rendering ->  View rendering monad result -> View rendering monad result

Note that this time, unlike in the case of `**>` the first operand is rendering, not a widget.

`<++` does the same, but the operands are reversed. The rendering is appended. 

      <++ ::  View rendering monad result -> rendering -> View rendering monad result
 
This weird combination, 

      getString Nothing <++  p <<  "text after the text box"

return:

      <input type="text" name=".." >  <p> text after the text box </p>

`p` produces a HTML paragraph  tag (it is from the blaze-html library), and the operator `<<` add content inside the tag.   Because the latter is "stronger" than  `<++`, the paragraph is created and assembled before the <++ incorporates that rendering to the widget.

How strong is a operator in relation to others? This is managed by the operator precedence. More on that later.

What if we want to enclose the rendering of the whole widget inside a HTML tag?

This expression:

       div <<<  getString Nothing <++  p <<  "text after the text box"

Will enclose all within a `div` tag. Why it does not enclose only the text box? because `<++` is stronger than `<<<`.  The latter is the weaker combinator. 

The type signature of `<<<` is:

       (<<<) ::  (rendering -> rendering ) -> View rendering monad result -> View rendering monad result.

This signature is similar to the one of `<<`: the first operand is a rendering tag that expect more rendering to enclose it,  in the case of `<<`  the rendering is as such. in the case of `<<<` the rendering is the one of the widget, and return a new widget.


Take care with the operator `<<<` since it is too weak. For example:

      b << "please enter the name" 
      ++> p <<< getString Nothing <++ p << "text after"

because ++> is stronger than <<<, it will get p for him, but because p is  not  of type  widget, but (rendering -> rendering ), Haskell will produce an horrendous message telling so.

To allow p to enclose right side and create a widget, to make ++> happy, just enclose it in parenthesis:

     b <<  "please enter the name" 
     ++> (p <<< getString Nothing <++ p << "text after")

The weakness of `<<<` is the source of most of the type errors when creating pages in MFlow.

This is the ordering of precedence of the main operators:

*  <<
*  <++, ++>
*  <**, **>
*  <|>
*  <<<

For a tutorial of how to use them within an application the [FP Complete introduction to MFlow](https://www.fpcomplete.com/user/agocorona/MFlow-tutoria)