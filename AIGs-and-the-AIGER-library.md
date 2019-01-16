AIG (and-inverter graph) is a form of representing circuits.
In order to understand the format better, read the [following](http://fmv.jku.at/aiger/FORMAT-20070427.pdf) basic guide. Explanation of more advanced feautures can be found [here](http://fmv.jku.at/papers/BiereHeljankoWieringa-FMV-TR-11-2.pdf). 

AIGER is alibrary that manipulates such file. It is open sources and written in C. Their [website](http://fmv.jku.at/aiger/) constains a lot of information.

Here are some important functionalities of the library:

* aigand     conjunction of all outputs
* aigbmc     new bounded model checker for format 1.9.x including liveness
*    aigdd      delta debugger for AIGs in AIGER format
 *   aigdep     determine inputs on which the outputs depend
  *  aigflip    flip/negate all outputs
   * aigfuzz    fuzzer for AIGS in AIGER format
    *aiginfo    show comments of AIG
*    aigjoin    join AIGs over common inputs
 *   aigmiter   generate miter of AIGER models
  *  aigmove    treat non-primary outputs as primary outputs
   * aignm      show symbol table of AIG   
*    aigor      disjunction of all outputs
 *   aigreset   normalize constant reset either to 0 or 1
  *  aigsim     simulate AIG from stimulus or randomly
   * aigsplit   split outputs into separate files
 *   aigstrip   strip simbols from AIG
  *  aigtoaig   converts AIG formats (ascii, binary, stripped, compressed)
   * aigtocnf   translate combinational AIG into a CNF
  *  aigtoblif  translate AIG into BLIF
   * aigtodot   visualizer for AIGs using 'dot' format
   * aigtosmv   translate sequential AIG to SMV format
   * andtoaig   translate file of AND gates into AIG
 *   aigunroll  time frame expansion for bmc (previously called 'aigbmc')
 *   bliftoaig  translate flat BLIF model into AIG
 *   mc.sh      SAT based model checker for AIGER using these tools
 *   smvtoaig   translate flat boolean encoded SMV model into AIG
 *   soltostim  extract input vector from DIMACS solution
 *   wrapstim   sequential stimulus from expanded combinational stimulus

