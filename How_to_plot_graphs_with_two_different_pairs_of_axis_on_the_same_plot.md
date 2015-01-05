You want to make a plot superposing two graphs, but each graph has a different set of axes. You want to use PGPLOT. 

You would need to run a program like this 
    
    #!/usr/bin/env perl
    
    use PDL;
    use PDL::Graphics::PGPLOT::Window;
    use PGPLOT;
    
    # Generate dataset
    $x=zeroes(100)-&gt;xlinvals(-10,10);
    $y=$x**2;
    $z=100*cos($x);
    
    # Open device
    $w=PDL::Graphics::PGPLOT::Window-&gt;new(Device=&gt;'twoaxis.ps/cps');
    
    # Plot first graph with axis
    $w-&gt;env(min($x),max($x),min($y),max($y),{PlotPosition=&gt;[0.15,0.85,0.15,0.85], Axis=&gt;['BNST','BNST'], XTitle=&gt;'x', YTitle=&gt;'y', Color=&gt;'blue'});
    $w-&gt;line($x,$y,{Color=&gt;'blue'});
    
    #Plot second graph with axis
    $w-&gt;env(min($x),max($x),min($z),max($z),{PlotPosition=&gt;[0.15,0.85,0.15,0.85], Axis=&gt;['CMST','CMST'], Color=&gt;'red'});
    
    pgsci(2);
    pgmtext('T',2.5,0.5,0.5,'x');
    pgmtext('R',2.5,0.5,0.5,'z');
    $w-&gt;line($x,$z,{Color=&gt;'red'});
    
    

To get a figure like this 

[Image:twoaxis.gif] 
