Here is a Perl one-liner to display all the available colour look up tables in [PDL::Graphics::LUT](http://pdl.sourceforge.net/PDLdocs/Graphics/LUT.html)
    
     perl -e 'use PDL;use PDL::Graphics::PGPLOT;                                     
     use PDL::Graphics::LUT;dev("/xs",3,15);                                         
     foreach(lut_names()){print"$_\n";ctab(lut_data($_));imag sequence(250,1);       
     text $_,20,-0.2,{CHARSIZE=&gt;20,LINEWIDTH=&gt;20,COLOUR=&gt;0};
     text $_,20,-0.2,{CHARSIZE=&gt;20,LINEWIDTH=&gt;1,COLOUR=&gt;1};}'
    

This produces a PGPLOT window with all the colour tables labelled with their name. 

To just see a list of available colour tables, use: 
    
     perl -e 'use PDL::Graphics::LUT;foreach(lut_names()){print"$_\n";}'
    

[Image:ColorTables.png] 
