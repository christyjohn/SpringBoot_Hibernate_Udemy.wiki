## Important Lombok Annotations

* `@NoArgsConstructor`
* `@RequiredArgsConstructor` (Creates a constructor with all fields marked with `@NonNul` or is `final`.
* `@Getter` and `@Setter`
* `@Data` (combination of @Getter, @Setter, @ToString, and @EqualsAndHashCode)
* `@SuperBuilder`- calls the super constructor. Use code similar to below.

 > in your child class, you will need these annotations:

`@Data`
`@SuperBuilder`
`@NoArgsConstructor`
`@EqualsAndHashCode(callSuper = true)`

> in your parent class:

`@Data`
`@SuperBuilder`
`@NoArgsConstructor`
