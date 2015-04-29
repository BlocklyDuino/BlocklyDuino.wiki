# NOTE: This page is outdated as of the update of BlocklyDuino to the newest Blockly in early 2015. There is no longer a "keepers" section. 
[Hopefully it will be updated soon!]


***


Creating a new arduino block contains three step work:

1. Define a new block 
2. Register to workspace 
3. Generate code

### Preparation

You have to host BlocklyDuino in a web server to test new blocks.
BlocklyDuino provide some bootstrap sample blocks for you to create new blocks.

### Register to workspace 

Open /blockly/demos/blocklyduino/frame.html and uncomment a line within "var keepers" in the init function:

```
    //'custom_read','custom_write',
```

Open the browser and you'll see there is a new 'Custom' Panel shown in the fly menu and now you have two sample blocks (one read, one write) already there. Nice start.

Note that once you create a new block, you have to explicitly declare the block in the 'keepers' list to show it on the workspace.

### Define a new block

Open /blockly/generators/arduino/custom.js . This is a full functional declaration file that responsible for:

* Declare functional block
* Generate Arduino code

The read block looks like this

```
//define read block
Blockly.Language.custom_read = {
  category: 'Custom',
  helpUrl: '',
  init: function() {
    this.setColour(230);
	this.appendDummyInput("")
	    .appendTitle("CustomRead PIN#")
	    .appendTitle(new Blockly.FieldDropdown(profile.default.digital), "PIN");
    this.setOutput(true, Boolean);
    this.setTooltip('input block');
  }
};
```

follow [How to define new blocks](http://code.google.com/p/blockly/wiki/DefiningBlocks) docs in Blockly wiki to define your own blocks.

BlocklyDuino provide several parameters that helps define Arduino related PINs and ports:

* profile.default.digital : define default digital pins 
* profile.default.analog : define default analog pins
* profile.default.analog : define default serial port

You can add new board profile in Arduino.js.

Check [How to define new blocks](http://code.google.com/p/blockly/wiki/DefiningBlocks) in Blockly wiki for detail.

### Generate code

```
Blockly.Arduino.custom_write = function() {
  var dropdown_pin = this.getTitleValue('PIN');
  var value_num = Blockly.Arduino.valueToCode(this, 'NUM', Blockly.Arduino.ORDER_ATOMIC);
  value_num = value_num.replace('(','').replace(')','');

  var code = 'analogWrite('+dropdown_pin+','+value_num+');\n';
  return code;
};
```

There are three kinds of definitions can be put before real code:

* include
* global variable declaration
* variable setup

For example, to generate the code for servo motor, we need

```
Blockly.Arduino.definitions_['define_custom_read'] = '#include &lt;Servo.h&gt;\n';
Blockly.Arduino.definitions_['var_custom_read'+dropdown_pin] = 'Servo servo_'+dropdown_pin+';\n';
Blockly.Arduino.setups_['setup_custom_read_'+dropdown_pin] = 'servo_'+dropdown_pin+'.attach('+dropdown_pin+');\n';
```

To drag a Servo move blcok into workspace, it will generate following source:

```
#include <Servo.h>

Servo servo_1;

void setup()
{
  servo_1.attach(1);

}

void loop()
{
  analogRead(null)
  servo_1.write();
  delay(0);

}
```

Check [How to generate code from new blocks](http://code.google.com/p/blockly/wiki/GeneratingCode) in Blockly wiki for detail.

### Contribute your work

Once you create a set of new block, Please [fire a issue](https://github.com/gasolin/BlocklyDuino/issues) on github and append your modified custom.js.

With your kindly share, everyone will have more blocks to choose.

### Reference

The easiest way to define a functional block is through [Block Factory](http://blockly-demo.appspot.com/blockly/demos/blockfactory/index.html). But the generated code needs some tweak for BlocklyDuino use.

Don't forget BlocklyDuino is fully based-on Blockly. You can follow [How to define new blocks](http://code.google.com/p/blockly/wiki/DefiningBlocks) docs in Blockly wiki to define your own blocks and [How to generate code from new blocks](http://code.google.com/p/blockly/wiki/GeneratingCode).