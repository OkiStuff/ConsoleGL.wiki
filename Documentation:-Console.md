# Documentation: Console
This is the Documentation for the class **Console**
## What is it
Console is the most important class in ConsoleGL. That is where the rendering is done, where the processing of the color happens. And much more.
## Methods
The Most important Method of the Console class is Draw()
### Draw()
Draw() Draws stuff to the Console

Params:
 - object: What you want to get Drawn to the console

Usage:
```ruby
Console.Draw(LongSquare(Color.GREEN))
```

addColor() is the second most important method of Console
### addColor()
addColor() adds Color to text. A normal user don't be using this, but ConsoleGL uses addColor() a bunch. You have been using it without even knowing :)

Params:
 - X = Color ID. You Dont have to worry about this it is already handled by thing like Color.RED etc.
 - S = String or Number that will be printed to the console

Usage:
```ruby
Console.Draw(Console.addColor(33, "Hello")) #Output: Hello in Yellow
```

Up next is a bunch of the objects that you can render
### LineVertical()
LineVertical() returns a colored ─

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(Console.LineVertical(Color.BLUE))
```

### LineHorizontal()
LineHorizontal() returns a colored │

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(LineHorizontal(Color.BLUE))
```

### BigSquareMiddle()
BigSquareMiddle() returns a colored ■

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(BigSquareMiddle(Color.BLUE))
```

### BigSquareTop()
BigSquareTop() returns a colored ▀

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(BigSquareTop(Color.BLUE))
```

### BigSquareBottom()
BigSquareBottom() returns a colored ▄

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(BigSquareBottom(Color.BLUE))
```

### LongSquare()
LongSquare() returns a colored █

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(LongSquare(Color.BLUE))
```

### PixelDown()
PixelDown() returns a colored .

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(PixelDown(Color.BLUE))
```

### PixelMiddle()
PixelDown() returns a colored ·

Params:
 - color: Color (example: Color.RED)

Usage:
```ruby
Console.Draw(PixelMiddle(Color.BLUE))
```

We are now done with the objects

Time for some methods that help you render these

### DrawWithNewLine()
We already looked at Draw() but here is one that might help you guys out

But this one always adds a new line at the end

Params:
 - object: What you want to get Drawn to the console

Usage:
```ruby
Console.DrawWithNewLine(LongSquare(Color.GREEN))
```

### NewLine()
Do you want to not have a newline always at the end. Newline() will help you with that. Place it wherever you want a new line and boom. a new line

Params:
 NONE

Usage:
```ruby
while True do

    Console.Draw(LongSquare(Color.GREEN))
    Console.Draw(LongSquare(Color.GREEN))
    Console.NewLine
end
```

### Clear()
Clear the screen

Params: NONE

Usage:
```ruby
Console.Clear()
```

### SetTitle()
Change the Title of the console

Params:
 - title: String

Usage:
```ruby
Console.Title("Template")
```

### SetConsoleColor()
Change the Background and Foreground Color. [For Color info go into the terminal and type color \]

Params:
 - value

Usage:
```ruby
Console.SetConsoleColor("fc")
```

### ResetConsoleColor()
Resets the Console Colors

