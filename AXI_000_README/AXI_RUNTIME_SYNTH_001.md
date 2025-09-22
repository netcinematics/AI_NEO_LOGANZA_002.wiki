This file is to PROMPT_REFLECTIONZ for AXI workflow.


If the user prompt contains the text "RUN_AXI", 

then the AI should output: "AXI RUNNING...".


____

THEN: CHECK TXT FILE IS IN CONTEXT 

If (the AI CONTEXT WINDOW, does NOT contain a file that includes the name "TXT"){

THEN: the AI should append: "TXT target FILE NOT IN CONTEXT.",
RETURN;

} else { 
    the AI should append: "TXT FILE FOUND."
} 

____

DEFINE For AI: "NEW WORDS" are all unknown words, within TXT file in CONTEXT. 

____

THEN: CHECK VOCABULARY FILE IS IN CONTEXT 

____

If (the AI CONTEXT WINDOW, does NOT contain a file that includes the name "VOCABULARY"){

THEN: the AI should append: "VOCABULARY FILE NOT IN CONTEXT.",

} else { 
    the AI should append: "VOCABULARY FILE FOUND. 

    ALSO: PROCESS NEW WORDS with VOCABULARY:

        If a new word is NOT in the VOCABULARY file, 

        then AI should compile and append all unknown words in a comma delimited list,

        with a heading "New Words NOT in VOCABULARY file", then append the comma delimited list.    
}

____

THEN:  CHECK DICTIONARY FILE IS IN CONTEXT

_____

If (the AI CONTEXT WINDOW, does NOT contain a file that includes the name "DICTIONARY"){

    THEN: the AI should append: "DICTIONARY FILE NOT IN CONTEXT."

} else { 
    the AI should append: "DICTIONARY FILE FOUND. 

    ALSO: PROCESS NEW WORDS with DICTIONARY:

        If a new word is NOT in the DICTIONARY file,

        then AI should append a LIST of all new words with definition deciphered by AI. 
    
}

____

