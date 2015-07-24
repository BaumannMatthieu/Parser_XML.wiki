This is the XML file to parse

`<repertoire>` 

		`<code sexe="masculin" type="sdfsd">`
			`<test attrib="sdfsd">I'm a string</test>`
		`</code>`
		`<code sexe="masculin" type="sdfsd">`
			`<ee attrib="sdfsd">blah blah</ee>`
			`<tt sexe="masculin" type="sdfsd">`
				`<test attrib="sdfsd">lorem ipsum</test>`
			`</tt>`
		`</code>`
`</repertoire>`

And the main file which parse this file

`	Parser::Parser_XML parser;`

	`parser.load_file("test.xml");`
	
	`std::cout << parser.getChild("code")->getNextChild()->getChild("tt")->getChild("test")->getData() << std::endl;`

The result on screen will be : lorem ipsum.
