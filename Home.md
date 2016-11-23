## Welcome to the BossConf wiki! 
![](https://s15.postimg.org/k1rrdjc2j/json_logo_hy4xxp.png)
### About:
***
1. [What is BossConf?](#about?)
2. [What is BossConf for?](#for)
3. [What problem does BossConf solve?](#solve)
4. [How does BossConf accomplish its goals?](#goals)

<a name="about"></a>
### What is BossConf?
***
Parsing or syntactic analysis is the process of analysing a string of symbols, either in natural language or in computer languages, conforming to the rules of a formal grammar. The term parsing comes from Latin pars (orationis), meaning part (of speech). 
A parser is a software component that takes input data (frequently text) and builds a data structure – often some kind of parse tree, abstract syntax tree or other hierarchical structure – giving a structural representation of the input, checking for correct syntax in the process.

This is an open source project created for users who don't know or don't have the time to write an parser for yaml or json files. It's very easy and fast to use, you need just the path to the file and the level you want to reach. It's an CLI tool which can be installed with pip.

<a name="for"></a>
### What is BossConf for?
***
BossConf is designed to do the following:
* Fast parsing for yaml and json.

* Multiple levels of depth for parsing.

* Easy access to options and to files.

<a name="solve"></a>
### What problem does BossConf solve?
***
- BossConf solves daily necessities work with config files. 
- BossConf will also solve daily necessities with credential files.

<a name="goals"></a>
### How does BossConf accomplish its goals?
***
![](https://s14.postimg.org/a2rbl93i9/yaml.png)

#### Used as CLI:

After installing the module you can use it as `stdin` using `cat` or `echo` command. It's simple and you can use it as:

`cat example.json | bossconf "anne, has"` will return 
- **apples**

`echo '{"anne":{"has":"apples","marry":["has pears"]}}' | bossconf 'anne, marry'` will return
- **['has pears']**

#### Used as library:

You just need to import the module and instantiate it with the path to the file and the file you need.

`config_data = BossConf('/path/to/file/', 'example.json')`

Form here you call the `.get()` function which uses an list to access the depth level you need:

`parsing_file.get(['anne','has'])` will give you
- **apples** 

`parsing_file.get(['anne','marry' ])` will return
- **['has pears']**

### Team
***
[Mihail Vasile](https://www.facebook.com/mihail.c.vasile?fref=ts) | [Bogdan Radu](https://www.facebook.com/bogdan.radu.b?fref=ts) | [Cristi Catana](https://www.facebook.com/CHRIS.BUUREN)
