
		@user1 challenge @user2
		tweet: @user2 you have been challenged by @user! accept?

		@user2 accept @user1
		tweet: @user1 @user2 has accepted. FIGHT!

		# user1 has initiative
		@user1 attack @user2
		@user2 #block @user1
		# when a user blocks, they lose a chance to attack
		tweet: @user1 attacked @user2, blocked (-5HP)

		@user1 attack @user2
		@user2 attack @user1
		# two tweets happen at this point, because user1's attack has been resolved (with no block)
		tweet: @user1 attacked @user2 (-10HP)
		tweet: @user2 attacked @user1 (-12HP)

		@user1 attack @user2
		@user1 attack @user2
		tweet: one at a time, @user1!

		@user2 attack @user1
		tweet: @user1 attacked @user2, miss (-2HP)
		tweet: @user2 attacked @user1, crit (-18HP)

		etc..
