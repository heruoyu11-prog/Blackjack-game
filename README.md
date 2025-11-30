# Blackjack-game
#include <iostream>
#include <ctime>

using namespace std;

int main() {
   
    srand(time(0));
   
    string name;
    char hitStand;
    int playerTotal = 0;
    int botTotal = 0;
    int card = 0;
   
    // intro
    cout << "------- Welcome to Blackjack -------" << endl;
    cout << "What's your name?: ";
    cin >> name;
    cout << "Hello " << name << ", ready to try your luck against bot?" << endl << endl;
   
    // first two cards: player
    card = rand() % 11 + 1;
    cout << name << "'s first card: " << card << endl;
    playerTotal = playerTotal + card;
    card = rand() % 11 + 1;
    cout << name << "'s second card: " << card << endl;
    playerTotal = playerTotal + card;
   
    // first two cards: bot
    card = rand() % 11 + 1;
    //cout << "Bot's first card: " << card << endl;
    botTotal = botTotal + card;
    card = rand() % 11 + 1;
    //cout << "Bot's second card: " << card << endl << endl;
    botTotal = botTotal + card;
   
    //hit or stand loop
    do {
    cout << name << "'s total: " << playerTotal << endl;
    //cout << "Bot's total: " << botTotal << endl;
    cout << "Hit or stand?(H/S): ";
    cin >> hitStand;
   
    // if hit statement
    if (hitStand == 'h' || hitStand == 'H') {
        card = rand() % 11 + 1;
        cout << "New card: " << card << endl;
        playerTotal = playerTotal + card;
    }
   
    // if bot hits or stands statement
    if (botTotal < 18) {
        card = rand() % 11 + 1;
        cout << "Bot hits" << endl << endl;
        botTotal = botTotal + card;
    } else if (botTotal >= 18) {
        cout << "Bot stands, lets see how you do!" << endl << endl;
    }
   
    } while (playerTotal <= 21 && botTotal <= 21 && (hitStand != 's' && hitStand != 'S'));
   
    // game
    cout << "------- END -------" << endl;
    cout << name << "'s total: " << playerTotal << endl;
    cout << "Bot's total: " << botTotal << endl;
   
    if (botTotal > 21) {
        cout << "BOT BUSTS!" << endl;
        cout << name << " wins! Nice job, thanks for playing!";
    } else if (playerTotal > 21) {
        cout << "YOU BUST!" << endl;
        cout << "Bot wins. Nice try, thanks for playing!";
    } else if (botTotal == playerTotal) {
        cout << "Tie! Nice job, thanks or playing!";
    } else if (playerTotal > botTotal) {
        cout << "No busts, but " << name << " wins! Nice job, thanks for playing!";
    } else {
        cout << "No busts, but bot wins. Nice try, thanks for playing";
    }
   
    return 0;
}
