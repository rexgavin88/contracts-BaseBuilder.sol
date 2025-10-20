// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

/// @title Base Builder Example Contract
/// @author rex
/// @notice A simple example smart contract for Base Builders & Founders Guild verification.
/// @dev This contract stores and updates a message onchain.

contract BaseBuilder {
    string private message;

    constructor() {
        message = "Hello Base Builders!";
    }

    /// @notice Get the current message
    function getMessage() public view returns (string memory) {
        return message;
    }

    /// @notice Update the stored message
    /// @param newMessage The new message to set
    function setMessage(string calldata newMessage) external {
        message = newMessage;
    }
}
