Creating a new arduino block contains four steps:

1. Add to blocks/custom.js 
2. Add to generators/arduino/custom.js
3. Run build.py (requires python 2.x)
4. Add to toolbox

Note that the name custom.js is arbitrary.

### Preparation

You have to host BlocklyDuino in a web server to test new blocks.
BlocklyDuino provide some bootstrap sample blocks for you to create new blocks.


### Add to blocks/custom.js 

Open /blockly/blocks/custom.js. Copy and paste the following example code:

```


goog.provide('Blockly.Blocks.custom');

goog.require('Blockly.Blocks');

Blockly.Blocks['base_delay_example'] = {
  helpUrl: 'http://arduino.cc/en/Reference/delay',
  init: function() {
    this.setColour(120);
    this.appendValueInput("DELAY_TIME", 'Number')
        .appendField("Delay whee")
        .setCheck('Number');
    this.setInputsInline(true);
    this.setPreviousStatement(true, null);
    this.setNextStatement(true, null);
    this.setTooltip('Delay specific time');
  }
};

```

follow [How to define new blocks](http://code.google.com/p/blockly/wiki/DefiningBlocks) docs in Blockly wiki to define your own blocks.


### Add to generators/arduino/custom.js

Open /blockly/generators/arduino/custom.js. Copy and paste the following example code:


```


goog.provide('Blockly.Arduino.custom');

goog.require('Blockly.Arduino');


Blockly.Arduino.base_delay_example = function() {
  var delay_time = Blockly.Arduino.valueToCode(this, 'DELAY_TIME', Blockly.Arduino.ORDER_ATOMIC) || '1000'
  var code = 'delay(' + delay_time + ');\n';
  return code;
};
```


There are three kinds of definitions can be put before real code:

* include
* global variable declaration
* variable setup

For example, to generate the code for servo motor, we need

```
Blockly.Arduino.definitions_['define_custom_read'] = '#include <Servo.h>\n';
Blockly.Arduino.definitions_['var_custom_read'+dropdown_pin] = 'Servo servo_'+dropdown_pin+';\n';
Blockly.Arduino.setups_['setup_custom_read_'+dropdown_pin] = 'servo_'+dropdown_pin+'.attach('+dropdown_pin+');\n';
```

To drag a Servo move block into workspace, it will generate following source:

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


### Running build.py

Go to /blockly and run build.py. Something like this in the terminal:

```
cd blockly
python build.py
```

You need to run this every time you change a .js file, AFAIK.

Note that you will need to download closure; the python script will tell you how to do this if you haven't already.


### Add to toolbox

Open /blockly/apps/blocklyduino/index.html.  Scroll down to where you see

```
<xml id="toolbox" style="display: none">
    <category name="In/Out">
       ........
```
Add another category, like so:


```
<xml id="toolbox" style="display: none">
    <category name="An Example">
       <block type="base_delay_example"></block>
    </category>
    <category name="In/Out">
       ........
```

### Contribute your work

Once you create a set of new block, Please [fire a issue](https://github.com/gasolin/BlocklyDuino/issues) on github and append your modified custom.js.

With your kindly share, everyone will have more blocks to choose.

### Reference

The easiest way to define a functional block is through [Block Factory](http://blockly-demo.appspot.com/blockly/demos/blockfactory/index.html). But the generated code needs some tweak for BlocklyDuino use.

Don't forget BlocklyDuino is fully based-on Blockly. You can follow [How to define new blocks](http://code.google.com/p/blockly/wiki/DefiningBlocks) docs in Blockly wiki to define your own blocks and [How to generate code from new blocks](http://code.google.com/p/blockly/wiki/GeneratingCode).


## Other notes (Some of this may be out of date):

(Some of this may be out of date. For example, there is no longer a category in the block definition; the block appears in the <category> in which it is created in the toolbox in index.html.)

####Define a new block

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

BlocklyDuino provide several parameters that helps define Arduino related PINs and ports:

* profile.default.digital : define default digital pins 
* profile.default.analog : define default analog pins
* profile.default.analog : define default serial port

You can add new board profile in Arduino.js.

Check [How to define new blocks](https://developers.google.com/blockly/custom-blocks/overview) in Blockly wiki for detail.

#### Generate code

```
Blockly.Arduino.custom_write = function() {
  var dropdown_pin = this.getTitleValue('PIN');
  var value_num = Blockly.Arduino.valueToCode(this, 'NUM', Blockly.Arduino.ORDER_ATOMIC);
  value_num = value_num.replace('(','').replace(')','');

  var code = 'analogWrite('+dropdown_pin+','+value_num+');\n';
  return code;
};
```



Check [How to generate code from new blocks](http://code.google.com/p/blockly/wiki/GeneratingCode) in Blockly wiki for detail.

