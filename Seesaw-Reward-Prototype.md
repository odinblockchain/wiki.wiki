# ODIN Seesaw Reward Mechanism Proposal

## Key Information
ODIN Blockchain is unique in how the block rewards are divided between the Proposal System, Masternodes, and General Staking. During every block reward the budget percent (`x%`) is taken off the top leaving the remainder to be split between Masternodes and Stakers.

If during a given month 100% of the available Proposal rewards are not used, _they are simply not minted and effectively burned_ by never being created (and deflating the assumed circulating supply). **Compared to other Masternode Blockchains**, ODIN accounts for this Proposal budget for each block reward, others will simply *mint* the additional proposal funds thus inflating the circulating supply.

#### Proposal Budget Calculation:
![budgetAllocation = (blockReward * (budgetPercent/100));](https://latex.codecogs.com/gif.latex?%5Cinline%20budgetAllocation%20%3D%20%28blockReward%20*%20%28budgetPercent/100%29%29%3B)

#### Monthly Budget Calculation:

![monthlyBudget = (blockReward * (budgetPercent / 100)) * (60 * 24 * 30)](https://latex.codecogs.com/gif.latex?%5Cinline%20monthlyBudget%20%3D%20%28blockReward%20*%20%28budgetPercent%20/%20100%29%29%20*%20%2860%20*%2024%20*%2030%29)

#### Masternode Reward Calculation:

![masternodeReward = (blockReward-budgetAllocation) * (masternodeAllocPercent/100);](https://latex.codecogs.com/gif.latex?%5Cinline%20masternodeReward%20%3D%20%28blockReward-budgetAllocation%29%20*%20%masternodeAllocPercent/100%29%3B)

#### Staking Reward Calculation:

![stakingReward = (blockReward-budgetAllocation) * (stakingAllocPercent/100);](https://latex.codecogs.com/gif.latex?%5Cinline%20stakingReward%20%3D%20%28blockReward-budgetAllocation%29%20*%20%28stakingAllocPercent/100%29%3B)

## Without Seesaw
This is how the rewards are currently implemented in ODIN Blockchain. Using the same equations listed above, the only important change to take note of is the decreasing **Block Value Sum** which then affects the final amount of ODIN rewarded.

| Name      | Block Start | Block End | Proposal % Alloc. | Masternode % Alloc. | Staking % Alloc. | Block Value Sum | Ø For Proposal | Ø For Masternodes | Ø For Staking |
| --------- | ----------- | --------- | -----------------: | -------------------: | ----------------: | ---------------: | --------------: | -----------------: | -------------: |
| Yggdrasil | 139,884     | 665,484   | 10                | 60                  | 30               | 25              | 2.5            | 13.5              | 9             |
| Midgard   | 665,485     | 1,192,525 | 10                | 60                  | 30               | 20              | 2              | 10.8              | 7.2           |
| Nidhogg   | 1,192,525   | ∞         | 10                | 60                  | 30               | 15              | 1.5            | 8.1               | 5.4           |



## With Seesaw
The Seesaw implementation will build onto the already decreasing **Block Value Sum** by adjusting the reward allocation percentage between the Proposal Budget and General Staking. In this format, every year **5%** of the allocation is moved from Staking to Proposals, leaving Masternodes unaffected.

#### Why leave Masternodes unaffected?
We want to give the most value and rewards to those contributing greatly to the ODIN ecosystem. In this version, we are rewarding those whom have locked down 25,000 ODIN to secure the network and circulating supply compared to those that are only staking casually.

#### Why increase the Proposal Budget?
As ODIN Blockchain is a collaborative chain and effort, we want to ensure there is more potential funds made available to continue supporting powerful and creative initiatives.

| Name      | Block Start | Block End | Proposal % Alloc. | Masternode % Alloc. | Staking % Alloc. | Block Value Sum | Ø For Proposal | Ø For Masternodes | Ø For Staking |
| --------- | ----------- | --------- | -----------------: | -------------------: | ----------------: | ---------------: | --------------: | -----------------: | -------------: |
| Yggdrasil | 139,884     | 665,484   | 10                | 60                  | 30               | 25              | 2.5            | 13.5              | 9             |
| Midgard   | 665,485     | 1,192,525 | 15                | 60                  | 25               | 20              | 3              | 10.2              | 6.8           |
| Nidhogg   | 1,192,525   | ∞         | 20                | 60                  | 20               | 15              | 3              | 7.2               | 4.8           |


## Comparable blockchains with "Seesaw Rewards"

### PIVX
#### [Source](https://satoshiwatch.com/coins/pivx/in-depth/pivx-seesaw-reward-balance-system/)