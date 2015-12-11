Design Report
ECE287
Dr. Peter Jamieson
Jiawei Meng
Boyang Ma
 
 
 
 
Description 
 
For our final project, what we plan to do is to design a video game Tetris. Since this is a classical puzzle game, it is easy to operate. There will be four buttons on the control panel. Button 1 is used to spin the blocks, button 2 is designed for gravity, which means you can change the acceleration of gravity to let blocks land as fast as you want. The other two buttons are used to adjust the position of blocks, players can move blocks to either left or right to find the best position to land. There will be about 7 shapes of blocks and the goal of this game is to let blocks fully fill the bottom level, then the bricks of bottom level will disappear and one point will be counted every time when one line of cleaned.  a single line clear is worth 1 point, clearing two lines at once is worth 3 points If the height of the accumulated blocks is higher than the height of the screen, that is, the screen is locked, the game is over. The total game time is 30 seconds and the final score will be recorded.
  
Background Information
 
Codes and orders written with Quartus. There are many controls of this game such as move left, move right, totally change the shape of block, accelerate and reset. The reset can be achieved by rotating the blocks. Every block is randomly generated and once rows are filled with blocks, they will disappear and player will get score based on how many rows they canceled. There are seven types of blocks. This game is based on FPGA and players can play Tetris with DE2 board and the game video is showed in a VGA monitor. There will be a notice of the shape of next coming block.
 
 
 
Results of presentation
We have achieved much of what we expected in our proposal. During the presentation we have shown that there are blocks randomly drop from the top of screen then we are able to make it left or right by controlling them on buttons of DE2 board. On the left side of the screen it will show the shape of next coming block. Colors of coming ones and dropping ones are matched. There is a bug that is once we press rotate button, the block will change into a square block and leave a small block at top right corner. This bug may occur in the modules of block reducer because once blocks rotate, new block and odd block will overlap so there will be a square block at the beginning of rotating. There might be another small problem compared with rotating bug that is the coming block’s direction is not always as same as dropping block, which can be solved by rotating control. 

Below is some main sample code we wrote to realize the basic function of the tetris game.

I.
case(random_block_type)
				A:	begin
					next_block_shape <= BLOCK_S;
					next_block_color <= 3'b111;
					end
				
				B: begin
					next_block_shape <= BLOCK_0;
					next_block_color <= 3'b001;
					end
(We use the case statement to randomly generate the next block.)

II.
parameter BLOCK_0 = 3'd0,
				 BLOCK_I = 3'd1,
				 BLOCK_S = 3'd2,
				 BLOCK_Z = 3'd3,
				 BLOCK_L = 3'd4,
				 BLOCK_J = 3'd5,
				 BLOCK_T = 3'd6;
	
	parameter 
BLOCK_0_1 = 16'b0000011001100000,

BLOCK_I_1 = 16'b0000111100000000,
BLOCK_I_2 = 16'b0010001000100010,

BLOCK_S_1 = 16'b0000001101100000,
BLOCK_S_2 = 16'b0010001100010000,

BLOCK_Z_1 = 16'b0000011000110000,
BLOCK_Z_2 = 16'b0001001100100000,



BLOCK_I:	begin
							case(block_ID)
								2'd0:	pixel_map = BLOCK_I_2;
								2'd1:	pixel_map = BLOCK_I_1;
								default: pixel_map = BLOCK_I_1;
							endcase
						end
			
			BLOCK_S:	begin
							case(block_ID)
								2'd0:	pixel_map = BLOCK_S_2;
								2'd1:	pixel_map = BLOCK_S_1;
								default: pixel_map = BLOCK_S_1;
							endcase
						end

(This is code in our rotate file. What we did is assign positions for all the blocks in after different times of rotations. Each when we press the rotate button, the position of the block will be changed in order.)

III.
// Internal_state
//		0000	A	loadgame
//		0001	B	start
//		0010	C	new_block
//		0011	D	new_block_legal_check
//		0100	E	new_block_memory_write
//		0101	F	new_block_draw
//		0110	G	move_block
//		0111	H	move_block_legal_check
//		1000	I	move_block_memory_write
//		1001	J	move_block_draw
//		1010	K	row_check
//		1011	L	remove_row_memory_write
//		1100	M	game_over
//		1101	N	shift_block_legal_check
//		1110	O	rotate_block_legal_check
//		1111	P	ERROR

parameter	A = 4'b0000,
			B = 4'b0001,
			C = 4'b0010,
			D = 4'b0011,
			E = 4'b0100,
			F = 4'b0101,
			G = 4'b0110,
			H = 4'b0111,
			I = 4'b1000,
			J = 4'b1001,
			K = 4'b1010,
			L = 4'b1011,
			M = 4'b1100,
			N = 4'b1101,
			O = 4'b1110,
			P = 4'b1111;
				
(This is our main FSM of the whole game)

IV.
	C: //block_update_draw
			begin		
				if (specialC) // top of the box
				begin
				pixel_x <= 		GRID_LOCATION_X
								+ 	(counter16) % 4 * BLOCKSIZE 
								+	block_location_x * BLOCKSIZE
								+ 	add_to_x;
								
				pixel_y <= 		GRID_LOCATION_Y
								+ 	(counter16-4) / 4 * BLOCKSIZE
								+ 	add_to_y;
				end
				else
				begin
(This is part of VGA part, the code we used to draw the block.) 

Conclusion

 This design is not as difficult, the most important part is algorithm. You can regard the entire interface of game as a two-dimensional array. If the interface is 20 * 10 (20 rows, 10 lines) after adding if the entire line is equal to 10 then the line will be deleted. As for generating a variety of graphics module, this can be made by a coding for each model, and the use of case selection. Because the FPGA is unable to generate random numbers, it can only generate pseudo-random number, which can be achieved by changing the amount of time. For the student who is about to go over this project, he needs to familiar with FPGA and Verilog. Furthermore, knowledge of FPGA board is required as well.  


Citations
 
http://ieeexplore.ieee.org/xpls/abs_all.jsp?arnumber=6201435&tag=1
http://people.ece.cornell.edu/land/courses/ece5760/FinalProjects/f2008/aj77/aj77/finalreport.html

 

