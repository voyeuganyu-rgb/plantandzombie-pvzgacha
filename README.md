# plantandzombie-pvzgacha
Đây là một trò chơi lấy cảm hứng từ Plant and zombie nhưng ở phiên bản gacha
import java.util.ArrayList;
import java.util.List;
import java.util.Random;
import java.util.Scanner;

// 1. Định nghĩa độ hiếm của cây
enum Rarity {
    COMMON,     // Phổ biến (60%)
    RARE,       // Hiếm (30%)
    EPIC,       // Sử thi (8%)
    LEGENDARY   // Huyền thoại (2%)
}

// 2. Lớp định nghĩa Cây (Plant)
class Plant {
    String name;
    int damage;
    Rarity rarity;

    public Plant(String name, int damage, Rarity rarity) {
        this.name = name;
        this.damage = damage;
        this.rarity = rarity;
    }

    @Override
    public String toString() {
        return String.format("%-15s | Độ hiếm: %-10s | Sát thương: %d", name, rarity, damage);
    }
}

// 3. Hệ thống Gacha (Quay Cây)
class GachaSystem {
    private Random random = new Random();
    private List<Plant> pool = new ArrayList<>();

    public GachaSystem() {
        // Thêm các cây vào danh sách tổng (Pool)
        pool.add(new Plant("Peashooter", 20, Rarity.COMMON));
        pool.add(new Plant("Sunflower", 5, Rarity.COMMON)); // Sát thương thấp
        pool.add(new Plant("Wall-nut", 10, Rarity.COMMON));
        
        pool.add(new Plant("Snow Pea", 35, Rarity.RARE));
        pool.add(new Plant("Chomper", 50, Rarity.RARE));
        
        pool.add(new Plant("Cherry Bomb", 150, Rarity.EPIC));
        pool.add(new Plant("Melon-pult", 120, Rarity.EPIC));
        
        pool.add(new Plant("Cob Cannon", 300, Rarity.LEGENDARY));
        pool.add(new Plant("Doom-shroom", 400, Rarity.LEGENDARY));
    }

    // Hàm quay Gacha
    public Plant roll() {
        int chance = random.nextInt(100); // Random từ 0 đến 99
        Rarity rolledRarity;

        // Thiết lập tỷ lệ Gacha
        if (chance < 60) {
            rolledRarity = Rarity.COMMON;    // 60%
        } else if (chance < 90) {
            rolledRarity = Rarity.RARE;      // 30%
        } else if (chance < 98) {
            rolledRarity = Rarity.EPIC;      // 8%
        } else {
            rolledRarity = Rarity.LEGENDARY; // 2%
        }

        // Lọc ra các cây có độ hiếm vừa quay được
        List<Plant> availablePlants = new ArrayList<>();
        for (Plant p : pool) {
            if (p.rarity == rolledRarity) {
                availablePlants.add(p);
            }
        }

        // Chọn ngẫu nhiên 1 cây trong danh sách vừa lọc
        Plant drawn = availablePlants.get(random.nextInt(availablePlants.size()));
        return new Plant(drawn.name, drawn.damage, drawn.rarity);
    }
}

// 4. Lớp Chính - Quản lý Trò chơi
public class GachaPvZ {
    private static int gems = 500; // Tiền tệ để quay gacha
    private static List<Plant> inventory = new ArrayList<>();
    private static int currentWave = 1;

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        GachaSystem gacha = new GachaSystem();
        boolean isRunning = true;

        System.out.println("=== CHÀO MỪNG ĐẾN VỚI PLANTS VS ZOMBIES: GACHA EDITION ===");

        while (isRunning) {
            System.out.println("\n--- MENU CHÍNH ---");
            System.out.println("Đá quý (Gems): " + gems);
            System.out.println("1. Quay Gacha (100 Gems/lần)");
            System.out.println("2. Xem đội hình cây");
            System.out.println("3. Chiến đấu với đợt Zombie tiếp theo (Wave " + currentWave + ")");
            System.out.println("4. Thoát game");
            System.out.print("Lựa chọn của bạn: ");
            
            int choice = scanner.nextInt();

            switch (choice) {
                case 1:
                    if (gems >= 100) {
                        gems -= 100;
                        Plant newPlant = gacha.roll
