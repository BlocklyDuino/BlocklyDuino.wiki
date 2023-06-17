Blockly.Blocks['greeting_block'] = {
  init: function() {
    this.jsonInit({
      "message0": "Saudação %1",
      "args0": [
        {
          "type": "field_input",
          "name": "NAME",
          "text": "Mundo"
        }
      ],
      "output": "String",
      "colour": 230,
      "tooltip": "Retorna uma saudação",
      "helpUrl": ""
    });
  }
};

Blockly.JavaScript['greeting_block'] = function(block) {
  var name = block.getFieldValue('NAME');
  var code = "'Olá, ' + " + name;
  return [code, Blockly.JavaScript.ORDER_ATOMIC];
};
