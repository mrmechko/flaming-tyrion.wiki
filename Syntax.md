# Syntax elements

**`template-call`:** references a `template` from 

**`syn-feats`:**

**`syn-sem`:**

**`syn-sem-map`:**  contains a `syn-arg`, `syn-cat`, and a `sem-role`


```xml
<sense>                                                                                             
  <morph>                     
    <pos pos="v"/>            
    <word first-word="ability-verb-doesnotexist"/>
    <forms>                   
      -VB                          
      <nom><word first-word="ability"/></nom>      
    </forms>                      
  </morph>                    
  <relation label="inherit">  
    ont::able                     
  </relation>                    
  <syntax>                    
    <template-call template="ont::agent-effect-subjcontrol-templ"/>
    <syn-sem>                 
      <syn-sem-map syn-arg="lcomp" syn-cat="cp" sem-role="ont::formal"/>
      <syn-sem-map syn-arg="lsubj" syn-cat="np" head-word="?lsubjlex" sem-role="ont::agent"/>
    </syn-sem>                
  </syntax>                   
</sense>                      
```
*this nesting doesn't exactly make sense to me*