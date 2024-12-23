* TLL - toolcall
* TLC - toolcall, crash on error
* DOS - inline GS/OS call
* PSW - push word
* PSL - push long
* PLW - pull word
* PLL - pull long
* JVSL
* JVS
* JVCL
* JVC
* JPLL
* JPL
* JNEL
* JNE
* JMIL
* JMI
* JLTL
* JLT
* JLEL
* JLE
* JGEL
* JGE
* JEQL
* JEQ
* JCSL
* JCS
* JCCL
* JCC
* BSRL
* BSR
* BLE

# Implementation

```
dos       jsl  $E100A8
          dw   ]1
          adrl ]2
          eom

tll       ldx  #]1
          jsl  $E10000
          eom

tlc       ldx  #]1
          jsl  $E10000
          bcc  *+4
          brk  $00
          eom

psl       if   #,]1
          pea  ^]1
          pea  ]1
          else
          lda  ]1+2
          pha
          lda  ]1
          pha
          fin
          eom

psw       if   #,]1
          pea  ]1
          else
          lda  ]1
          pha
          fin
          eom

pll       pla
          sta  ]1
          pla
          sta  ]1+2
          eom

plw       pla
          sta  ]1
          eom

bsr       per  *+4
          bra  ]1
          eom

bsrl      per  *+5
          brl  ]1
          eom

jmi       bpl  *+5
          jmp  ]1
          eom

jpl       bmi  *+5
          jmp  ]1
          eom

jne       beq  *+5
          jmp  ]1
          eom

jeq       bne  *+5
          jmp  ]1
          eom

jlt       bge  *+5
          jmp  ]1
          eom

jge       blt  *+5
          jmp  ]1
          eom

ble       blt  ]1
          beq  ]1
          eom

jle       beq  *+4
          bge  *+5
          jmp  ]1
          eom

jcs       bcc  *+5
          jmp  ]1
          eom

jcc       bcs  *+5
          jmp  ]1
          eom

jvs       bvc  *+5
          jmp  ]1
          eom

jvc       bvs  *+5
          jmp  ]1
          eom

jmil      bpl  *+6
          jml  ]1
          eom

jpll      bmi  *+6
          jmp  ]1
          eom

jnel      beq  *+6
          jml  ]1
          eom

jeql      bne  *+6
          jml  ]1
          eom

jgel      blt  *+6
          jml  ]1
          eom

jltl      bge  *+6
          jml  ]1
          eom

jlel      beq  *+4
          bge  *+6
          jml  ]1
          eom

jcsl      bcc  *+6
          jml  ]1
          eom

jccl      bcs  *+6
          jml  ]1
          eom

jvsl      bvc  *+6
          jml  ]1
          eom

jvcl      bvs  *+6
          jml  ]1
          eom
```