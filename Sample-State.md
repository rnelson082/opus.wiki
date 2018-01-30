````
{
  entities: {
    profile: {
      1: { 
         id: 1 ,
         name: "James Smith",
         email: "jsmith@gmail.com",
         phone: "916-123-4567",
         school: "Jesuit High School",
         grade: 11,
         payment_plan: monthly,
         has_paid: false, 
         schedule: "Wednesdays",
         stats: {
        
         }
         repertoire: ["Concerto - Mozart", "Five Bagatelles - Finzi", "Rubank"]
      },
    }
    pledges: {
      3: {
         id: 3,
         project_id: 1,
         user_id: 1,
         account_balance: $10000,
         amount_pledged: $500
      }
    }
    rewards: {
      4: {
         id: 4,
         pledge_id: 1,
         reward_name: "Free strawberry shake + vanilla fries",
         amount_met: T/F
      }
     }
    categories: {
      5: {
         id: 5
         category_name: food
      }
    }
  }
  session: {
    currentUser: {
      id: 1,
      username: "Ricki N."
      email: "RickiRNelson@gmail.com"
      is_teacher: true
    }
  }
  ui: { loading: true/false }
  errors: {
    session: ["wrong password or username"],
    project: ["please give your project a name"],
    reward: ["reward must have a name"],
    pledges: ["pledge amount must be greater than 0"]
  }
}
