# FavoriteNumber.sol
Deploy a contract on Base

// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract FavoriteNumber {
    mapping(address => uint) public favorite;

    function setFavorite(uint _num) public {
        favorite[msg.sender] = _num;
    }
}
