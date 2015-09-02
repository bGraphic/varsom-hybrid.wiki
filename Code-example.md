Example of how to extend Parse.Object for use with angular.


```
/*jslint nomen:true */
/*global Parse, angular, adminApp */

adminApp.factory('Profile', function (CreditsBalance, Letter) {
    'use strict';
    var Profile = Parse.Object.extend("Profile", {
        // instance methods
        initialize: function() {
          
        },
        reset: function () {
            var self = this;
            this.fetch().then(function (profile) {
                return profile.get("user").fetch();
            }).then(function (user) {
                return Parse.Promis.as(self)
            });
        },
        fetchCreditsBalance: function () {
            var self = this;
            return CreditsBalance.forUser(this.get("user")).then(function(balances) {
                angular.forEach(balances, function (balance) {
                    if (balance.isOld)
                        self.oldCreditsBalance = balance;
                    else
                        self.creditsBalance = balance;
                });

                return Parse.Promise.as(balances);
            });
        },
        fetchRecipientCount: function() {
          var self = this;
          var Recipient = Parse.Object.extend("Recipient");
          var query = new Parse.Query(Recipient);
          query.limit(100);
          query.equalTo("user", this.get("user"));

          return query.count().then(function(count) {
            self.recipientCount = count;
            return Parse.Promise.as(count);
          });
        },
        fetchNextShippableLetter: function () {
          var self = this;
          return Letter.nextShippableForUser(this.get("user")).then(function(letter) {
              self.nextShippableLetter = letter;
              return Parse.Promise.as(letter);
          });
        },
        fetchRecentLetters: function () {
          var self = this;
          return Letter.recentForUser(this.get("user"), 3).then(function(letters) {
              self.recentLetters = letters;
              self.nextShippableLetter = Letter.nextShippableLetterInLetters(letters);
              return Parse.Promise.as(letters);
          });
        },
        fetchActiveMonthsCount: function () {
          var self = this;
          Letter.shippedForUserCount(this.get("user")).then(function(count) {
              self.activeMonthsCount = count;
              return Parse.Promise.as(count);
          });
        }
    }, {
        // class methods
        listAll: function (options) {
            var query = new Parse.Query(this);
            query.limit(1000);
            query.descending("createdAt");
            query.include("user");

            if(options && options.status) {
              query.containedIn("status", options.status);
            }
            return query.find();
        }
    });

    // getters
  
    Profile.prototype.__defineGetter__("user", function () {
        return this.get("user");
    });
  
    Profile.prototype.__defineGetter__("userId", function () {
        return this.user.id;
    });

    Profile.prototype.__defineGetter__("userName", function () {
        return this.user.get("username");
    });

    Profile.prototype.__defineGetter__("signupDate", function () {
        return this.user.createdAt;
    });

    Profile.prototype.__defineGetter__("monthsSinceSignup", function () {
        var signup = this.signupDate;
        var yearSignup = signup.getFullYear();
        var monthSignup = signup.getMonth();

        var today = new Date();
        var yearToday = today.getFullYear();
        var monthToday = today.getMonth();

        if(monthSignup === 0){ //Have to take into account
            monthSignup++;
            monthToday++;
        }

        return (yearToday-yearSignup)*12+(monthToday-monthSignup);
    });

    Profile.prototype.__defineGetter__("firstName", function () {
        return this.get("firstName");
    });

    Profile.prototype.__defineGetter__("lastName", function () {
        return this.get("lastName");
    });

    Profile.prototype.__defineGetter__("status", function () {
        return this.get("status");
    });

    // setters
    Profile.prototype.__defineSetter__("firstName", function (firstName) {
        this.set("firstName", firstName);
    });

    Profile.prototype.__defineSetter__("lastName", function (lastName) {
        this.set("lastName", lastName);
    });

    Profile.prototype.__defineSetter__("status", function (status) {
        this.set("status", status);
    });

    return Profile;
});

```