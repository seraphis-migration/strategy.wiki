# Loading keys

```mermaid
  flowchart TD

  A[.spkeys exists?]
  A -- Yes --> B[load seraphis wallet]
  A -- No --> D[.keys exists?]
  D -- Yes --> E[create .spkeys wallet from legacy wallet]
  D -- No --> F[create new seraphis wallet] 
```
If both .keys and .spkeys exist, then seraphis wallet will be loaded 


# Wallet tier 
```mermaid
  flowchart TD

  A[k_m == 0 ?]
  A -- Yes --> B[k_vb == 0 ?]
  A -- No --> C[Master]
  B -- Yes --> D[xk_ua == 0 ?]
  B -- No --> E[ViewAll]
  D -- Yes --> F[xk_fr == 0 ?]
  D -- No --> G[ViewReceived]
  F -- Yes --> H[AddrGen]
  F -- No --> I[FindReceived]
```


# Initializing a wallet

Three threads are launched:

1) Main thread 1: take care of the program flow.

2) Console handler thread 2: take care of console_handler.

3) Idle thread 3: idle thread to update wallet if new info is available.



```mermaid

  graph TD

    subgraph main_thread
      A["wallet3"]-->B["init"]
      B["init"]-->C["run"]
      C["run"]-->D["close
      -terminates all threads"]
    end

      subgraph console_handler_thread
      direction LR
      A["wallet3"] -.- H["creates terminal handle thread"]
      end
      subgraph idle_thread
      direction LR
      C["run"] -.- I["creates idle thread"]
      end

```

### Main thread

Responsible for program flow.
1) wallet3(): 
   - Generate wallet3 object.
   - Start console_handler thread.
2) wallet3.init(): 
   - Initialize wallet by opening a wallet file or create a new wallet.
3) wallet3.run():
   - Start idle thread.
   - Bind m_cmd_binder to console_handler thread.
4) wallet3.stop():
   - Terminate idle_thread.
   - Terminate console_handler thread.
  

### Console_handler thread

Responsible for processing commands in the console.


### Idle thread

Responsible for background refreshing and locking wallet if inactive (when desired).


back to [Documentation](https://github.com/seraphis-migration/strategy/wiki/Seraphis-Documentation)