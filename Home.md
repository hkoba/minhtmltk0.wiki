# About minhtmltk0

minhtmltk0 is a tiny demo of [tkhtml (tkhtml3)](http://tkhtml.tcl.tk/tkhtml.html).

You can use this by sourcing it from Tcl like following:

```tcl
source ./minhtmltk0.tcl
set win [minhtmltk .%AUTO%]
pack $win -fill both -expand yes

$win parse {
  <h2>Hello!</h2>
  <input type="submit" value="Hello!!!">
}

$win on submit {
  puts "Hello world!"
}
```

Also you can try this from ordinally shell like following:

```sh
./minhtmltk0.tcl --html='<h2>foo</h2>'

./minhtmltk0.tcl --file=index.html
```
