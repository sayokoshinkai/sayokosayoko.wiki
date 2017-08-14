package bobobo;
import java.util.InputMismatchException;
import java.util.Scanner;
public class God {

	public static void main(String[] args) {
		//変数宣言
		int[] onetou = new int[11];
		int[] twotou = new int[11];
		int[] flame = new int[11];
		int i = 1;
		int j = 1;
		int tenthree = 0;
		int tenflame;
		int total = 0;

		//キーボード準備
		Scanner scan = new Scanner (System.in);


		try{

			//入力
			for (i = 1; i < 11; i++  ){

				System.out.println(i + " フレームスタート");

				System.out.print("1投目を投げてください→");
				onetou[i] = scan.nextInt();

				if (onetou[i] > 10 ){
					System.out.println("範囲外です。やりなおし");
					break;
				}

				if (onetou[i] ==10){
					System.out.println("ストライク");
					twotou[i] = 0;
					if(i == 10){
						System.out.print("2投目を投げてください→");
						twotou[10] = scan.nextInt();
						if (twotou[i] > 10 ){
							System.out.println("範囲外です。やりなおし");

						}
						if (onetou[i] + twotou[i] == 10 ){
							System.out.println("10をこえてます。やりなおし。");

						}

						System.out.print("3投目を投げてください→");
						tenthree = scan.nextInt();
						if (tenthree > 10 ){
							System.out.println("範囲外です。やりなおし");

						}
					}
				}else{
					System.out.print("2投目を投げてください→");
					twotou[i] = scan.nextInt();
				}


			}
			//三投目
			System.out.print("3投目を投げてください→");
			tenthree = scan.nextInt();
			if (tenthree > 10 ){
				System.out.println("範囲外です。やりなおし");

			}

		}catch (InputMismatchException e) { // 文字列の場合エラー表示
			System.out.println("文字が入力されました。数字を入力してください。");
			System.out.println("スタートへ");
		}




			//１フレームごと計算
			for(j = 1;  j < 10 ; j++){
				i = 1;
				i++;
				flame[j] = onetou[i] + twotou[i];
				if(onetou[i] == 10 || twotou[i] == 10){

					flame[j] = 10 + onetou[i + 1] +twotou[i + 1];

					if(onetou[i + 1] == 10){

						flame[j] = 10 + 10 +onetou[i + 2];

						if(onetou[i + 2] == 10){

							flame[j] = 30;
						}
					}

				}else if (onetou[i] + twotou[i] == 10){

					flame[j] = 10 +onetou[i + 1];
				}
			}

			//10フレームのみ計算
			tenflame = onetou[10] + twotou[10] + tenthree;


			//合計計算
			for (i = 0; i < 11 ; i++){
				total += flame[i];
			}
			int sum = total + tenflame;

			System.out.println("合計は"+sum+"点です");
		}
	}





