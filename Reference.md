**LCDML - Menu Init**

`// menu element count - last element id`

`// this value must be the same as the last menu element`

`// the first element starts with `

`#define _LCDML_DISP_cnt XX `


`LCDML_DISP_init(_LCDML_DISP_cnt); // normal`

`LCDML_DISP_initParam(_LCDML_DISP_cnt); // when parameters are used (LCDML_backend_basics example)`

`// the first id begins with 0, next with 1, ...`

`LCDMenuLib_add     (id, group, prev_layer_element, new_element_num, lang_char_array, callback_function)`

`LCDMenuLib_addMenu (id, group, prev_layer_element, new_element_num, lang_char_array)`

`LCDMenuLib_addParam(id, group, prev_layer_element, new_element_num, lang_char_array, callback_function, parameter[0-255]) // needs LCDML_DISP_initParam`

`LCDML_DISP_createMenu(_LCDML_DISP_cnt);`


**LCDML - Menu Function**

**LCDML - Menu Control**


**LCDML - Backend Init**

**LCDML - Backend**


