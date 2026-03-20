# baseggghimport time
from collections import Counter
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

WINDOW_BLOCKS = 10
TOP_N = 5


def main():
    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect to Base RPC")

    print("Connected to Base")
    print("Tracking top active contracts...\n")

    last_block = w3.eth.block_number

    while True:
        try:
            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                from_block = current_block - WINDOW_BLOCKS
                to_block = current_block

                contract_counter = Counter()

                for b in range(from_block, to_block + 1):
                    block = w3.eth.get_block(b, full_transactions=True)

                    for tx in block.transactions:
                        if tx.to:
                            contract_counter[tx.to] += 1

                print(f"\nBlocks {from_block} → {to_block}")

                for addr, count in contract_counter.most_common(TOP_N):
                    print(f"{addr} → {count} tx")

                last_block = current_block

            time.sleep(3)

        except Exception as e:
            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
