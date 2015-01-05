PDL provides great number crunching capabilities to Perl and [SDL_Perl](http://sdl.perl.org) provides game-developer quality real-time bitmapping and sound. You can use PDL and SDL_Perl _together_ to create real-time, responsive animations and simulations. In this section we will go through the pleasures and pitfalls of working with both powerhouse libraries. 

Note that throughout this documentation, I will refer to SDL_Perl simply using SDL or sdl. Hopefully it will be clear from the context whenever I refer to the underlying C library, though when in doubt I will try to disambiguate with SDL (C) or SDL_Perl. 

If you want to grab a complete working example that you can play with, see Section 6.4. But please read through this document because there's a lot of ground I cover that isn't necessarily obvious from the example code. 

[[_TOC_]]

## Old SDL_Perl interface

Please be aware that much of the code in this example uses SDL_Perl v 2.2.4, which is the version currently available from CPAN. The SDL_Perl developers are hard at work rewriting SDL_Perl, to be released as SDL_Perl 3.0 soon. The new version of SDL_Perl is not backwards compatible. Check back with this page after SDL_Perl 3.0 has been released to get the updated commands. 

## Perl's SDL in a nutshell

SDL stands for Simple DirectMedia Layer. It's a cross-platform library written in C that's meant to handle all of the low-level graphics and sound stuff. You can read more about SDL (C) here: http://www.libsdl.org/. Because SDL_Perl is focused on high efficiency, it has a raw but clean feel to it. We will focus for now on using SDL_Perl to handle images for us. Handling sound may some day be the focus of another chapter. 

We will be using Perl's SDL module, not SDL's C library directly. Fortunately, Perl's SDL module has a small collection of very simple tutorials that perfectly introduce basic usage. You can find them here: http://sdl.perl.org/tutorials/. Another excellent and very substantial introduction can be found here: http://arstechnica.com/gaming/news/2006/02/games-perl.ars 

SDL is not a Perl core module, so you'll need to install it before moving forward. Before moving on, go through some of the tutorials and play around with SDL a little bit. Continue on once you think you've got the hang of it. 

## SDL - power through simplicity

One of the first questions you're bound to ask when you begin using SDL for your own work (either the C library or the Perl bindings) is, "How do I draw a line?" As it turns out, you don't! SDL's pixmap capabilities are just that - pixmap capabilities. If you want to draw a line, you'll have to do it manually. 

For example, here is a very poorly implemented hack (read - don't do this at home) that will draw a simple sine-wave graph: 
    
    
    #!/usr/bin/perl
    use warnings;
    use strict;
    
    use SDL;
    use SDL::App;
    use SDL::Rect;
    use SDL::Color;
    
    # User defined pen-nib size.
    my $nib_size = 3;
    
    # Create the SDL App
    my $app = SDL::App-&gt;new(
    	-width  =&gt; 640,
    	-height =&gt; 480,
    	-depth  =&gt; 16,
    	-title  =&gt; "Hello, World!",
    );
    
    # our nib will be white
    my $nib_color = SDL::Color-&gt;new(
    		-r =&gt; 0xff,
    		-g =&gt; 0xff,
    		-b =&gt; 0xff,
    	);
    
    # and our nib will be represented by a rectangle
    # (Alternatively, you could use an image, which would allow
    # for pretty anti-aliasing if you created it in GIMP with
    # antialiasing)
    my $nib = SDL::Rect-&gt;new(
    	-height =&gt; $nib_size,
    	-width  =&gt; $nib_size,
    );
    
    # now draw a sine wave (wthout covering up previously drawn rectangles)
    my $t = 0;
    my $t_step = 2**-4;
    for($t = 0; $t 

Wait a second, you say, this doesn't seem either powerful or simple! You're right, but that's not because SDL is a poor tool. Rather, this example targets SDL's weaknesses rather than its strenghts. 

If you need to make a plot, use PLplot or PGPLOT. If you need to make something move, use SDL. And if you want to win the admiration of PDL developers far and wide, write a module that allows you to send the output of PLplot or PGPLOT to SDL, so that you could have animated graphs. 

## Example 1: Model of a 2-D Noninteracting Gas

In this section we'll develop a fully working animation/simulation. We'll start with something quite simple for now and expand it as we go along. The goal of this example is for it to work, not to be well-designed. For a discussion of making your simulations well-designed, read below. 

We will separate our program into two parts: the computational logic and the animation logic. Here's the introduction and the computational part: 

### Computational Logic
    
    
    #!/usr/bin/perl
    # A simple simulation
    use warnings;
    use strict;
    use PDL;
    
    # Set up the system parameters, including random positions and velocities.
    my $d_t = 2**-3;
    my $side_length = 200;
    my $numb_of_atoms = 100;
    my $positions = random(2, $numb_of_atoms) * $side_length;
    my $velocities = random(2, $numb_of_atoms) * 6;
    
    sub compute {
    	$positions += $d_t * $velocities;
    }
    

If you've ever written a simulation, you'll probably object that we don't have any iteration over time. You're right, but it turns out that the timing works much better in SDL's application loop than in our computational logic. The purpose of the computational logic is to let us focus on encoding our system's dynamics without having to worry about the application logic. In this case, the computational logic simply updates the positions of the particles according to their velocities. 

### Animation Logic

We next need to figure out how the application is actually going to run and display anything. We'll do this in two stages, the application intialization and the application loop. 

Here's some initialization code to get started; put this below the code already supplied above: 
    
    
    use SDL;
    use SDL::App;
    use SDL::Rect;
    use SDL::Color;
    
    # Create the SDL App
    my $app = SDL::App-&gt;new( -width  =&gt; $side_length, -height =&gt; $side_length, 
    				-title  =&gt; "Simple Simulation!", -depth  =&gt; 16, );
    
    # white particles on a black background
    my $particle_color = SDL::Color-&gt;new( -r =&gt; 0xff, -g =&gt; 0xff, -b =&gt; 0xff, );
    my $bg_color = SDL::Color-&gt;new( -r =&gt; 0x00, -g =&gt; 0x00, -b =&gt; 0x00, );
    
    # rectangles for the particles and the background
    my $particle = SDL::Rect-&gt;new( -height =&gt; 5, -width  =&gt; 5, );
    my $bg = SDL::Rect-&gt;new( -height =&gt; $side_length, -width =&gt; $side_length, );
    

Hopefully this is straightforward code. We pull in our library dependencies and then create a few objects with the necessary properties. If these commands seem foreign to you, go ahead and read those tutorials I referenced at the top of this page. Finally, we get to the actual application loop: 
    
    
    # Run the simulation by (1) computing the updated positions, (2)clearing the canvas, (3)drawing
    # the new particles, (4) updating the visual display, and (5) pausing before continuing:
    for(my $t = 0; $t 

When you run this code (combined with the code already supplied), you should get a bunch of particles slowly drifting down and to the right. Not all that interesting, but then again, we have a simulation up and working! Cool!. 

### Disappearing Particles!

Some of the particles can drift off the screen. It's not implausible or unphysical, but the whole point of this exercise is to be able to watch what are system is doing, so we should probably find a way to keep then on our screen. 

The root of the problem is that our computational code is rather dumb because it doesn't check to see if the particle is about to go off the screen. To fix this, we need to update our computational code to look like this: 
    
    
    sub compute {
    	$positions += $d_t * $velocities;
    	
    	# Find all particles that are 'outside' the box, place them back in
    	# box, and reverse their directions
    	my ($bad_pos, $bad_vel)
    		= where($positions, $velocities, $positions &gt; $side_length);
    	$bad_vel *= -1;
    	$bad_pos .= 2 * $side_length - $bad_pos;
    }
    

With this change to the code, you should get particles that 'bounce' when the reach the far edge. This is far from satisfactory, however, because the values returned by the compute code are the upper-left corner of each particle's rectangle. As a result, the particles nearly go off the screen before they bounce. To fix this, we modify the compute function to work with the container's effective side length instead of the full length: 
    
    
    my $effective_length = $side_length - 5;
    sub compute {
    	$positions += $d_t * $velocities;
    	
    	# Find all particles that are 'outside' the box and push them back in the
    	# opposite direction, reversing their directions, too.
    	my ($bad_pos, $bad_vel)
    		= where($positions, $velocities, $positions &gt; $effective_length);
    	$bad_vel *= -1;
    	$bad_pos .= 2 * $effective_length - $bad_pos;
    }
    

So far I've been carrying that explicit constant of 5 to represent the size of the particles. We should put that in a variable somewhere so that it's a bit more self documenting. Go ahead and call it 
    
    $particle_size

and put it near the top. Also, the velocities are rather silly - we don't have any negative velocities. Let's try using 
    
    grandom

to get a velocity distribution that's a random number selected from a Gaussian distribution. Now your variable initialization code should look something like this: 
    
    
    # Set up the system parameters, including random positions and velocities.
    my $d_t = 2**-3;
    my $side_length = 200;
    my $particle_size = 5;
    my $numb_of_atoms = 100;
    my $positions = random(2, $numb_of_atoms) * $side_length;
    my $velocities = grandom(2, $numb_of_atoms) * 5;
    

### Disappearing Particles, take 2

Unless you experience an unusual circumstance, all of the particles will quickly shrivel up and disappear! What's going on? It turns out we have a problem with our computational logic again, but we are also running into strange behavior from SDL. We'll take a look at SDL's weird behavior first. 

Clearly the particle rectangle's size is not supposed to change, but somehow it does. To convince yourself of this, modify the 
    
    for

loop in the application loop so it looks more like this, which explicitly sets the box size for every particle that's drawn: 
    
    
    	for(my $i = 0; $i 

Now it's clear that although we still have particles flying off the screen up and to the left, they are no longer shriveling away, so clearly the behavior is due to a changing box size. This strange behavior is due to SDL's response to a negative position for a rectangle - it just resizes the rectangle so that only the portion of the rectangle that's in positive territory remains. The upshot is that you must always be aware if your code is going to draw a rectangle at a negative position, and you must handle each such case with care. For example, if you decide to use so-called circular boundary conditions, in which case a particle that reaches the right edge of the screen flows onto to the left edge at the same height, you should explicitly check for such particles in the application loop and draw them separately. 

The particles no longer shrivel up, but they are still disappearing because we forgot to set up a physical boundary condition on the uppper and left edges of our container. To fix that, we modify the compute function to check for negative positions. (With this next bit of code in place, you can now remove the explicit particle-sizing that we put in with the previous code because the particles no longer shrivel up.) 
    
    
    sub compute {
    	$positions += $d_t * $velocities;
    	
    	# Find all particles that are 'outside' the box and push them back in the
    	# opposite direction, reversing their directions, too.
    	my ($bad_pos, $bad_vel)
    		= where($positions, $velocities, $positions &gt; $effective_length);
    	$bad_vel *= -1;
    	$bad_pos .= 2 * $effective_length - $bad_pos;
    	
    	($bad_pos, $bad_vel) = where($positions, $velocities, $positions 

And there you have it! We have a fully fledged simulation of noninteracting particles in a box! 

## What's in a Name? Pesky conflicts with main::in()

If you've been running your simulations along with the demo, you'll almost certainly have noticed an error looking something like this: 
    
    Prototype mismatch: sub main::in (;@) vs none at ./sdlsandbox.pl line 36
    

This is the unfortunate consequence of both SDL and PDL exporting their 
    
    in

function to their enclosing namespace. The standard solution to this is to modify one of your 
    
    use

lines so it looks like 
    
    use PDL qw( !in );
    

Unfortunately, PDL doesn't listen you what you say when it imports functions into the namespace. As far as I can tell, neither does SDL. The best way to fix this problem is to encapsulate one of the two pieces of code into its own package. This not only gets rid of the warning but it also forces us to have a slightly stronger separation between computaiton and animation code. 

Purists will rightly claim that I am still using global variables to share data between the two types of code, but will wrongly argue that this is a poor practice. I work with global variables because it keeps the code simple. It is well known that global variables do not scale well, so if the project became much larger I'd set up a My::Compute class or My::Animate class to make for an even cleaner separationg between the two ideas. Such code would require initializers and accessors for all the data, good for solving compilcated problems but too complicated for our purposes. And what's Perl if it's not pragmatic? 

### Solution 1: Explicit scoping using packages

Tweak your code a bit so that you call 
    
    use PDL;

within the MyCompute package, and place all of the piddles within that package space: 
    
    
    package MyCompute;
    use PDL;
    my $positions = random(2, $numb_of_atoms) * $side_length;
    
    # ... and later
    package main;
    use SDL;
    
    # ... and later, tweak the application loop
    for(my $t = 0; $t 

And now everything should run fine, without any more warnings! 

### Solution 2: Removing SDL's in or PDL's in from the symbol table

Sometimes your animation and computation code strongly intertwine, in which case the above solution doesn't work. If you find that you don't need to use one of PDL's or SDL's 
    
    in

function in your own code, go ahead and remove it from the main symbol table. You can always get back to it later by fully qualifying the function call, as in 
    
    SDL::in()

. If you call 
    
    in

as a method on a piddle, like 
    
    $some_piddle-&gt;in

, you don't even need 
    
    in

in your main symbol table because Perl will automatically look for 
    
    PDL::in

. Anyway, to remove SDL's 
    
    in

function, use code like this: 
    
    
    # use SDL, but remove SDL's 'in' function before loading PDL
    use SDL;
    BEGIN {
    	delete $main::{in};
    }
    use PDL;
    

If you would rather have SDL's 
    
    in

function in your main symbol table, reverse the placement of 
    
    use SDL

and 
    
    use PDL

in the previous example: 
    
    
    # use PDL, but remove its 'in' function before loading SDL
    use PDL;
    BEGIN {
    	delete $main::{in};
    }
    use SDL;
    

## Making the simulation interactive

As the closing portion of this chapter, we'll consider how to make the simulation interactive. SDL captures keyboard and mouse behavior, so putting this into our simulator is straightforward. 

### Present state of the code

Before moving into getting user interaction, I first want to be sure we're working with the same code. In particular, I've made a couple of important modifications so that this code is slightly different from what we were working with above. I'll point out those differences as we come to them. Here's the program as it stands, from top to bottom: 
    
    
    #!/usr/bin/perl
    # A simple simulation
    use warnings;
    use strict;
    
    ## Global Variables ##
    
    # Set up the system parameters, including random positions and velocities.
    my $d_t = 2**-3;
    my $side_length = 200;
    my $particle_size = 5;
    my $numb_of_atoms = 100;
    
    ## Computational Stuff ##
    
    package MyCompute;
    use PDL;
    my $positions = random(2, $numb_of_atoms) * $side_length;
    my $velocities = grandom(2, $numb_of_atoms) * 6;
    my $effective_length;
    
    sub compute {
    	my $effective_length = $side_length - $particle_size;
    
    	# update the positions.  For a real simulation, this is the interesting part
    	$positions += $d_t * $velocities;
    	
    	# Check boundary conditions.  Find all particles that are 'outside' the box,
    	# place them back in the box, and reverse their directions
    	my ($bad_pos, $bad_vel)
    		= where($positions, $velocities, $positions &gt; $effective_length);
    	$bad_vel *= -1;
    	$bad_pos .= 2 * $effective_length - $bad_pos;
    	
    	($bad_pos, $bad_vel) = where($positions, $velocities, $positions 

So there it is, top to bottom, in about 75 lines. 

### Listening to Events

To respond to user interactions, we have to listen to user events using an SDL::Event object. So first, add this line with our other use statements: 
    
    use SDL::Event;
    

and then be sure to create an event object amongst the animation initialization code: 
    
    my $event = new SDL::Event;
    

Finally, we need to update the application loop so that it examines and responds to events. Replace the current application loop with this code: 
    
    
    # Run the simulation
    while(1) {
    	MyCompute::compute();
    
    	# Clean the canvas
    	$app-&gt;fill( $bg, $bg_color);
    	for(my $i = 0; $i 

Now the animator will run indefinitely, until you explicitly tell it to close. (You may have noticed before that the application would not close even if you told it to close. Now we've fixed that.) 

### Responding to events

When SDL gets a mouse response or a keyboard key press, it tells you with an event. The naive way to process these event is with a series of if statements. Don't do that. 

Instead, create a dispatch table, which is nothing more than a hash whose values are the subroutines you want to have run when an event happens. Replace the application loop with the following code: 
    
    
    # event dispatch table, describing how to respond when the user presses a key
    my $keyname_dispatch_table = {
    	'up'	=&gt; \&incr_particle_size,	# up key makes particles larger
    	'down'	=&gt; \&decr_particle_size,	# down key makes particles smaller
    	'space'	=&gt; sub { $d_t = -$d_t	},	# space-bar reverses time
    	'.'	=&gt; sub { $d_t *= 1.1	},	# right-angle-bracket fast-forwards
    	','	=&gt; sub { $d_t /= 1.1	},	# left-angle-bracket slows down
    	'q'	=&gt; sub { exit;		},	# q exits
    };
    
    sub incr_particle_size {
    	$particle_size++;
    	$particle-&gt;height($particle_size);
    	$particle-&gt;width($particle_size);
    }
    
    sub decr_particle_size {
    	$particle_size-- if $particle_size &gt; 1;
    	$particle-&gt;height($particle_size);
    	$particle-&gt;width($particle_size);
    }
    
    
    # Run the simulation
    while(1) {
    	MyCompute::compute();
    
    	# Clean the canvas
    	$app-&gt;fill( $bg, $bg_color);
    	for(my $i = 0; $i 

Dispatch tables allow for powerful methods of abstracting your program logic. Now adding a new event handler is as easy as updating the dispatch table! And if you press an unrecognized key, the dispatch table will respond by telling you the name if the key, which can come in handy when you want to add more ways to interact with the simulation. 

As written, you can now increase or decrease the particle size using the up and down arrow keys, you can increase or decrease the time-step by using the right or left angle-brackets, you can reverse time using the space bar, or you can quit by pressing q. 

You can handle much more complicated events, check for modifier keys (like shift, control and alt), and much more using SDL. Check their documentaiton for more details! 

### Final State of the Code

Just so that you've got a complete working example, here is the final state of the code, clocking in at a mere 115 lines: 
    
    
    #!/usr/bin/perl
    # A simple simulation
    use warnings;
    use strict;
    
    ## Global Variables ##
    
    # Set up the system parameters
    my $d_t = 2**-3;
    my $side_length = 200;
    my $particle_size = 5;
    my $numb_of_atoms = 100;
    
    
    ## Computational Stuff ##
    package MyCompute;
    
    use PDL;
    my $positions = random(2, $numb_of_atoms) * $side_length;
    my $velocities = grandom(2, $numb_of_atoms) * 6;
    my $effective_length;
    
    sub compute {
    	$effective_length = $side_length - $particle_size;
    
    	# update the positions.  For a real simulation, this is the interesting part
    	$positions += $d_t * $velocities;
    	
    	# Check boundary conditions.  Find all particles that are 'outside' the box,
    	# place them back in the box, and reverse their directions
    	my ($bad_pos, $bad_vel)
    		= where($positions, $velocities, $positions &gt; $effective_length);
    	$bad_vel *= -1;
    	$bad_pos .= 2 * $effective_length - $bad_pos;
    	
    	($bad_pos, $bad_vel) = where($positions, $velocities, $positions 

Next, if you want to model interactions among particles, you could write code in the compute function to handle that for you. If you wanted to use little balls instead of the boxes we've used here, you could create your own images and use an SDL::Surface to load the image. You can't resize an image using SDL, but then you'd probably be working with real interactions anyway, like a Coulomb force, in which case you'd really be adjusting the interaction strength, not the particle size. 

## Directions for future work

I have a couple of ideas for future work combining PDL and SDL. 

  1. PLplot driver thingy that creates plots that can be blitted onto an app. This way, having a graph plotting along side your simulation would be straightforward. 
  2. Write a function to convert SDL::Surface to a collection of rgba piddles. We might even be able to convince the piddle to work directly with the memory allocated for the SDL::Survace object for super-fast PDL-based image manipulations. As an added bonus, you'd be able to slice and dice! 
