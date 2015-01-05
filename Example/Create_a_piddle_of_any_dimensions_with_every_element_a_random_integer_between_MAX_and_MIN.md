   perldl&gt; $a = (( (zeroes( &lt;dim&gt; [, &lt;dim&gt; ..] ))-&gt;random * ( &lt;max&gt; - &lt;min&gt; + 1 )) + &lt;min&gt; )-&gt;floor
    

For example, a 5, 5, 3 piddle with random integers between 1000 and 500 
    
       perldl&gt; $a = (( (zeroes( 5, 5, 3 ))-&gt;random * ( 1000 - 500 + 1 )) + 500 )-&gt;floor
       perldl&gt; p $a
       perldl&gt; p $a
       [
        [
         [ 759  780  741  581  828]
         [1000  521  826  706  904]
         [ 583  972  852  812  987]
         [ 680  545  512  620  716]
         [ 588  737  659  641  919]
        ]
        [
         [664 535 829 972 524]
         [970 728 859 775 849]
         [783 511 909 737 952]
         [746 602 817 625 824]
         [557 702 735 529 934]
        ]
        [
         [839 814 908 984 590]
         [518 761 661 877 523]
         [904 728 810 528 820]
         [530 576 850 639 941]
         [831 874 662 965 601]
        ]
       ]
    

Per Chris Marshall, zeroes() is not needed to start the piddle. The following works just as well, with less typing 
    
       perldl&gt; $a = (random(5,5,3)*(1000-500+1)+500)-&gt;floor
    
