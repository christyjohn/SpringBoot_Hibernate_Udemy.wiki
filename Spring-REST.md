#### Annotations ####

* `@RestController`
* `@RequestMapping(<path>)`
    - _usage  _- `@RequestMapping("/api/v1"` - Added to the Controller class.
* `@GetMapping(<path>)`
    - _usage_ - `@GetMapping("/products")` - Added to methods.
* `@PathVariable`
    - _usage_ - 
        `@GetMapping("/products/{productId}")
        public Product getProduct(@PathVariable int productId) { 
         ... 
        }`

#### Exception Handling ####
