ok so uhhhh
this should be enough for u to figur this out im lazy

run .tard file with `py [directory to interpreter source code] [directiory to .tard file]`
```
set{ x = ! }
write( hello world @x )
```
gives output: `hello world!` 
``` 
set{ x = deez }
set{ y = nutz }
func{ x = write( @x @y ); write( @x ); write( @y ) }
x( )
```
gives output: 
`deez nutz`
`deez`
`nutz`
``` 
prompt( enter your name: to name )
write( @name )
```
gives output:
`enter name: [insert name]`
`[insert name]`
```
write( hello )
break( )
write( world )
```
gives output: 
`hello`
`world`
```
write( hello )
clear( )
write( world )
```
gives output: `world`
```
set{ x = e }
set{ y = e }
if{ @x == @y: write( x = y ): write( x != y ) }
edit{ x = e }
edit{ y = f }
if{ @x != @y: write( x != y ): write( x = y ) }
```
gives output: 
`x = y`
`x != y`
