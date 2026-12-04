---
title: Houdini
draft: false
tags:
created: 2024-02-24T22:50
updated: 2024-02-24T23:29
---


# Links
## [[Solaris]]
## [[APEX]]
## [[Useful Nodes]]

# Handy HScript Expressions
These are some handy expressions that I commonly end up using that are really annoying to figure out again.

## Looping Frame Numbers with an offset and padding
#### `padzero(4,(($F4-1001)%58)+1001`
This expression will loop frame numbers from 1001->1058
`1001` = First frame number in the sequence
`58`     = Number of frames in the sequence
`4`       = Padding of the sequence 
I use this most commonly to loop animated textures, in cases where your render sequence is longer than the number of frames in the animated texture.