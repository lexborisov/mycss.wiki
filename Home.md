### For devel

If we need added some custom Selector Functions (like a "::my-function(blah)"), set next steps:

0. Add subtype to `enum mycss_selectors_sub_type` in `mycss/selectors/myosi.h`
1. Create Value function for your Selector Function in `mycss/selectors/value.h` and `mycss/selectors/value.c`
2. Add Destroy function to index in `mycss_selectors_value_function_destroy_map` in `mycss/selectors/value_resource.h`
3. Add function to `mycss/selectors/function.h` and `mycss/selectors/function.c`
4. Add to parsers index `mycss_selectors_function_parser_map_by_sub_type`
5. Add function to `my $func_map` in Perl script `utils/functions.pl` and run script for rebuild `mycss_selectors_function_begin_map_index` index. Replace `mycss_selectors_function_begin_map_index` in `mycss/selectors/function_resource.h`
6. Add handler for Print value for your function to `mycss/selectors/init.c` to function `mycss_selectors_print_selector`
