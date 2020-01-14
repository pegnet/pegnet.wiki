# Hard Fork Testing

Every time pegnet implements a new hard fork, developers will want to test their local apps against the change. In order to simulate a hard fork locally, `pegnetd` and `pegnetd` have a hidden flag to trigger the latest hard fork for a given branch. Before explaining how to use this flag, please be familiar with setting up a [local development network](https://github.com/pegnet/pegnet/wiki/Developer-Enviroment).

You should read this guide all the way through before setting up a new network. And if necessary, clear all existing state/databases before setting up a new network.

## Prepping the network

To test a hard fork, it is recommended to build some blocks and state using the most recent `master` branch code. Feel free to create some addresses, balances, transactions, etc. 

## Simulating the fork

Both `pegnet` and `pegnetd` should be used with the flag `--testing` in a local development environment. There is an additional flag `--testingact=HEIGHT`. This height will become the latest fork activation height.

For example. If `master` is currently on opr version `3`, the `--testingact` flag will control the activation height for version 4. If `--testingact` is not provided, then version `4` will be active at height 0. This means you must always provide this flag, otherwise your local state could jump from v3 -> v4 -> v3 -> v4. This has unknown consequences.

### Resetting pegnet states/databases

```
rm ~/.pegnet/data_MainNet
rm ~/.pegnetd/mainnet
```

## Run the fork

Pegnetd
```
pegnetd --testing --log trace --testingact 100
```

Pegnet miner
```
pegnet --testing --log debug --testingact 100 --miners 1 --top 50
```

Heights below 100 will be the master version, and heights above the height become the latest fork.

# Testing the fork itself

If you are testing the fork itself instead of external apps, you will likely have to run the fork more than once. Resetting your databases in between each test. Some examples to test:

### Test Scenario: Master -> Latest Code switch

1. Run pegnet/pegnetd on master until block height 20.
2. Restart pegnet/pegnetd on develop with `--testingact=40`
3. Wait for the fork
4. Check results

### Test Scenario: Master -> Latest Code switch with old miners

1. Run pegnet/pegnetd on master until block height 20.
2. Run an additional pegnet on master (do not terminate)
2. Restart pegnet/pegnetd on develop with `--testingact=40`
3. Wait for the fork (keeping that one old miner)
4. Check results

### Test Scenario: Latest code only

1. Run pegnet/pegnetd on develop with `--testingact=40`
4. Check results, ensuring before 40 is not activated early.

### Test Scenario: Late upgrade

1. Run pegnet/pegnetd on master until block height 20.
2. Restart pegnetd on develop with `--testingact=10`
3. Pegnetd should fail to launch, as it has late fork upgrade protection