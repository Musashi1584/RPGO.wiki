**Specialization Weights**

Each specialization can have these three weights configured:

`iWeightPrimary`
`iWeightSecondary`
`iWeightComplementary`

These weights determine how often the spec will be randomly picked as primary, secondary and complementary. 

- The weight is an integer value, the higher the number, the more often the spec will be picked. 
- All three weights are set to `1` by default. 
- If a weight is set to `0`, then this spec will never be picked in that role.