# MyContract8.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "@openzeppelin/contracts/token/ERC721/ERC721.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract SimpleNFT is ERC721, Ownable {
    uint256 private _tokenIdCounter;

    constructor() ERC721("Simple NFT", "SNFT") Ownable(msg.sender) {}

    function mint() external onlyOwner {
        _tokenIdCounter++;
        _safeMint(msg.sender, _tokenIdCounter);
    }
}
