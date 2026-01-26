#### Annotations ####

* `@RestController`
* `@RequestMapping(<path>)`
    - *** usage *** - `@RequestMapping("/api/v1"` - Added to the Controller class.
* `@GetMapping(<path>)`
    - *** usage *** - `@GetMapping("/products")` - Added to methods.
* `@PathVariable`
    - *** usage *** - 
        `@GetMapping("/products/{productId}")
        public Product getProduct(@PathVariable int productId) { 
         ... 
        }`